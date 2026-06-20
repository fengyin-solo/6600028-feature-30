<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useFluidStore } from '../store/fluid'

const store = useFluidStore()
const canvas = ref<HTMLCanvasElement | null>(null)

const W = 800
const H = 500

const mousePos = ref<{ x: number; y: number } | null>(null)
const isMouseInside = ref(false)
const isDragging = ref(false)
const dragStart = ref<{ x: number; y: number } | null>(null)
const dragCurrent = ref<{ x: number; y: number } | null>(null)
const ripples = ref<Array<{ x: number; y: number; radius: number; maxRadius: number; alpha: number }>>([])
const pulsePhase = ref(0)
const _mouseUpHandled = ref(false)

function velocityToColor(speed: number): string {
  // Blue (slow) -> Green (medium) -> Red (fast)
  const maxSpeed = 200
  const t = Math.min(speed / maxSpeed, 1)
  const hue = (1 - t) * 240 // 240=blue, 120=green, 0=red
  const sat = 80
  const light = 40 + t * 20
  return `hsl(${hue}, ${sat}%, ${light}%)`
}

function draw() {
  const ctx = canvas.value?.getContext('2d')
  if (!ctx) return

  // Clear
  ctx.fillStyle = '#0c1222'
  ctx.fillRect(0, 0, W, H)

  // Draw boundary walls
  ctx.strokeStyle = '#475569'
  ctx.lineWidth = 3
  ctx.strokeRect(2, 2, W - 4, H - 4)

  // Draw grid (faint)
  ctx.strokeStyle = '#1e293b'
  ctx.lineWidth = 0.3
  for (let x = 0; x < W; x += 50) {
    ctx.beginPath()
    ctx.moveTo(x, 0)
    ctx.lineTo(x, H)
    ctx.stroke()
  }
  for (let y = 0; y < H; y += 50) {
    ctx.beginPath()
    ctx.moveTo(0, y)
    ctx.lineTo(W, y)
    ctx.stroke()
  }

  if (!store.engine) return

  // Draw density heatmap background (low-res)
  const gridSize = 20
  const gw = Math.ceil(W / gridSize)
  const gh = Math.ceil(H / gridSize)
  const densityGrid = new Float32Array(gw * gh)
  for (const p of store.engine.particles) {
    const gx = Math.floor(p.x / gridSize)
    const gy = Math.floor(p.y / gridSize)
    if (gx >= 0 && gx < gw && gy >= 0 && gy < gh) {
      densityGrid[gy * gw + gx] += p.density
    }
  }
  const maxDens = Math.max(...densityGrid, 1)
  for (let gy = 0; gy < gh; gy++) {
    for (let gx = 0; gx < gw; gx++) {
      const d = densityGrid[gy * gw + gx]
      if (d > 0) {
        const alpha = Math.min(d / maxDens * 0.15, 0.15)
        ctx.fillStyle = `rgba(59, 130, 246, ${alpha})`
        ctx.fillRect(gx * gridSize, gy * gridSize, gridSize, gridSize)
      }
    }
  }

  // Draw particles
  const particles = store.engine.particles
  for (const p of particles) {
    const speed = Math.sqrt(p.vx * p.vx + p.vy * p.vy)
    const color = velocityToColor(speed)
    const radius = 4

    ctx.beginPath()
    ctx.arc(p.x, p.y, radius, 0, Math.PI * 2)
    ctx.fillStyle = color
    ctx.fill()
  }

  // FPS overlay
  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(W - 80, 5, 75, 22)
  ctx.fillStyle = '#22c55e'
  ctx.font = 'bold 12px monospace'
  ctx.fillText(`FPS: ${store.fps}`, W - 74, 20)

  // Frame count
  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(W - 120, 30, 115, 22)
  ctx.fillStyle = '#94a3b8'
  ctx.font = '11px monospace'
  ctx.fillText(`Frame: ${store.frameCount}`, W - 114, 44)

  // Update pulse animation phase
  pulsePhase.value = (pulsePhase.value + 0.05) % (Math.PI * 2)
  const pulse = 0.5 + 0.5 * Math.sin(pulsePhase.value)

  // Draw click ripples
  ripples.value = ripples.value.filter(r => r.alpha > 0.02)
  for (const ripple of ripples.value) {
    ripple.radius += 3
    ripple.alpha *= 0.92
    ctx.strokeStyle = `rgba(255, 255, 255, ${ripple.alpha})`
    ctx.lineWidth = 2
    ctx.beginPath()
    ctx.arc(ripple.x, ripple.y, ripple.radius, 0, Math.PI * 2)
    ctx.stroke()
  }

  // Interaction preview: show area-of-effect + strength while hovering
  if (isMouseInside.value && mousePos.value) {
    const mx = mousePos.value.x
    const my = mousePos.value.y
    const r = store.interactionRadius
    const s = store.interactionStrength
    const maxStrength = 1000
    const t = Math.min(s / maxStrength, 1)
    const hue = (1 - t) * 120 // 120=green (weak) -> 0=red (strong)

    // Pulse-expanded outer ring (animated)
    const pulseR = r + pulse * 6
    const pulseGrad = ctx.createRadialGradient(mx, my, r * 0.7, mx, my, pulseR)
    pulseGrad.addColorStop(0, `hsla(${hue}, 90%, 60%, 0)`)
    pulseGrad.addColorStop(0.6, `hsla(${hue}, 90%, 60%, ${0.08 + pulse * 0.12})`)
    pulseGrad.addColorStop(1, `hsla(${hue}, 90%, 60%, 0)`)
    ctx.fillStyle = pulseGrad
    ctx.beginPath()
    ctx.arc(mx, my, pulseR, 0, Math.PI * 2)
    ctx.fill()

    // Radial fill mirrors the impulse's linear falloff (strongest at center)
    const grad = ctx.createRadialGradient(mx, my, 0, mx, my, r)
    grad.addColorStop(0, `hsla(${hue}, 90%, 60%, ${0.25 + t * 0.25})`)
    grad.addColorStop(0.5, `hsla(${hue}, 90%, 60%, ${0.12 + t * 0.12})`)
    grad.addColorStop(1, `hsla(${hue}, 90%, 60%, 0)`)
    ctx.fillStyle = grad
    ctx.beginPath()
    ctx.arc(mx, my, r, 0, Math.PI * 2)
    ctx.fill()

    // Concentric rings showing strength falloff at 25%/50%/75%
    const ringAlphas = [0.6, 0.4, 0.25]
    const ringRatios = [0.25, 0.5, 0.75]
    for (let i = 0; i < 3; i++) {
      const ringR = r * ringRatios[i]
      ctx.strokeStyle = `hsla(${hue}, 90%, 65%, ${ringAlphas[i] * (0.6 + pulse * 0.4)})`
      ctx.lineWidth = 1
      ctx.setLineDash([3, 4])
      ctx.beginPath()
      ctx.arc(mx, my, ringR, 0, Math.PI * 2)
      ctx.stroke()
    }
    ctx.setLineDash([])

    // Radial spokes showing directionality
    const spokeCount = 8
    for (let i = 0; i < spokeCount; i++) {
      const angle = (i / spokeCount) * Math.PI * 2
      const innerR = 8
      const outerR = r * (0.85 + pulse * 0.1)
      const x1 = mx + Math.cos(angle) * innerR
      const y1 = my + Math.sin(angle) * innerR
      const x2 = mx + Math.cos(angle) * outerR
      const y2 = my + Math.sin(angle) * outerR
      ctx.strokeStyle = `hsla(${hue}, 90%, 65%, ${0.25 + t * 0.35})`
      ctx.lineWidth = 1
      ctx.beginPath()
      ctx.moveTo(x1, y1)
      ctx.lineTo(x2, y2)
      ctx.stroke()
    }

    // Dashed ring = exact area-of-effect boundary
    ctx.strokeStyle = `hsl(${hue}, 90%, 60%)`
    ctx.lineWidth = 2
    ctx.setLineDash([6, 4])
    ctx.beginPath()
    ctx.arc(mx, my, r, 0, Math.PI * 2)
    ctx.stroke()
    ctx.setLineDash([])

    // Center dot marks the click target (pulsing)
    const centerDotR = 3 + pulse * 1.5
    ctx.fillStyle = `hsl(${hue}, 90%, 68%)`
    ctx.beginPath()
    ctx.arc(mx, my, centerDotR, 0, Math.PI * 2)
    ctx.fill()

    // Drag direction vector (when dragging)
    if (isDragging.value && dragStart.value && dragCurrent.value) {
      const sx = dragStart.value.x
      const sy = dragStart.value.y
      const cx = dragCurrent.value.x
      const cy = dragCurrent.value.y
      const dx = cx - sx
      const dy = cy - sy
      const dist = Math.sqrt(dx * dx + dy * dy)

      if (dist > 5) {
        // Arrow line
        const arrowLen = Math.min(dist, r * 1.5)
        const angle = Math.atan2(dy, dx)
        const endX = sx + Math.cos(angle) * arrowLen
        const endY = sy + Math.sin(angle) * arrowLen

        ctx.strokeStyle = `hsl(${hue}, 95%, 65%)`
        ctx.lineWidth = 3
        ctx.lineCap = 'round'
        ctx.beginPath()
        ctx.moveTo(sx, sy)
        ctx.lineTo(endX, endY)
        ctx.stroke()

        // Arrow head
        const headLen = 12
        const headAngle = Math.PI / 6
        ctx.fillStyle = `hsl(${hue}, 95%, 65%)`
        ctx.beginPath()
        ctx.moveTo(endX, endY)
        ctx.lineTo(
          endX - Math.cos(angle - headAngle) * headLen,
          endY - Math.sin(angle - headAngle) * headLen
        )
        ctx.lineTo(
          endX - Math.cos(angle + headAngle) * headLen,
          endY - Math.sin(angle + headAngle) * headLen
        )
        ctx.closePath()
        ctx.fill()

        // Direction indicator circles along the vector
        const dotCount = Math.min(Math.floor(dist / 20), 5)
        for (let i = 1; i <= dotCount; i++) {
          const dotT = i / (dotCount + 1)
          const dotX = sx + dx * dotT
          const dotY = sy + dy * dotT
          const dotR = 2 + (1 - dotT) * 3
          ctx.fillStyle = `hsla(${hue}, 95%, 70%, ${0.4 + (1 - dotT) * 0.5})`
          ctx.beginPath()
          ctx.arc(dotX, dotY, dotR, 0, Math.PI * 2)
          ctx.fill()
        }

        // Drag strength multiplier indicator
        const dragMult = Math.min(dist / 50, 2)
        const boxW = 80
        const boxH = 20
        let labelX = endX + 12
        let labelY = endY - boxH - 6
        if (labelX + boxW > W - 4) labelX = endX - boxW - 12
        if (labelY < 4) labelY = endY + 12

        ctx.fillStyle = 'rgba(0, 0, 0, 0.75)'
        ctx.fillRect(labelX, labelY, boxW, boxH)
        ctx.strokeStyle = `hsla(${hue}, 95%, 65%, 0.9)`
        ctx.lineWidth = 1
        ctx.strokeRect(labelX + 0.5, labelY + 0.5, boxW - 1, boxH - 1)

        ctx.fillStyle = `hsl(${hue}, 95%, 72%)`
        ctx.font = 'bold 11px monospace'
        ctx.fillText(`×${dragMult.toFixed(1)}`, labelX + 8, labelY + 14)
      }
    }

    // Numeric tooltip: radius & strength (edge-aware placement)
    const boxW = 96
    const boxH = isDragging.value ? 50 : 32
    let labelX = mx + 12
    let labelY = my - boxH - 6
    if (labelX + boxW > W - 4) labelX = mx - boxW - 12
    if (labelY < 4) labelY = my + 12

    ctx.fillStyle = 'rgba(0, 0, 0, 0.72)'
    ctx.fillRect(labelX, labelY, boxW, boxH)
    ctx.strokeStyle = `hsla(${hue}, 90%, 60%, 0.85)`
    ctx.lineWidth = 1
    ctx.strokeRect(labelX + 0.5, labelY + 0.5, boxW - 1, boxH - 1)

    ctx.fillStyle = `hsl(${hue}, 90%, 72%)`
    ctx.font = 'bold 11px monospace'
    ctx.fillText(`半径 ${r}`, labelX + 8, labelY + 13)
    ctx.fillText(`力度 ${s}`, labelX + 8, labelY + 26)
    if (isDragging.value) {
      ctx.fillStyle = '#94a3b8'
      ctx.font = '10px monospace'
      ctx.fillText('拖拽施加方向力', labelX + 8, labelY + 42)
    }
  }
}

let raf: number | null = null
function animate() {
  draw()
  raf = requestAnimationFrame(animate)
}

function toCanvasCoords(e: MouseEvent) {
  if (!canvas.value) return null
  const rect = canvas.value.getBoundingClientRect()
  const scaleX = W / rect.width
  const scaleY = H / rect.height
  return {
    x: (e.clientX - rect.left) * scaleX,
    y: (e.clientY - rect.top) * scaleY,
  }
}

function onClick(e: MouseEvent) {
  if (!store.engine) return
  if (_mouseUpHandled.value) {
    _mouseUpHandled.value = false
    return
  }
  if (isDragging.value) return
  const p = toCanvasCoords(e)
  if (!p) return
  store.engine.applyImpulse(p.x, p.y, store.interactionStrength, store.interactionRadius)
  ripples.value.push({
    x: p.x,
    y: p.y,
    radius: 5,
    maxRadius: store.interactionRadius,
    alpha: 0.6,
  })
}

function onMouseDown(e: MouseEvent) {
  const p = toCanvasCoords(e)
  if (!p) return
  _mouseUpHandled.value = false
  isDragging.value = true
  dragStart.value = { ...p }
  dragCurrent.value = { ...p }
  mousePos.value = { ...p }
}

function onMouseMove(e: MouseEvent) {
  const p = toCanvasCoords(e)
  if (!p) return
  mousePos.value = p
  if (isDragging.value) {
    dragCurrent.value = { ...p }
  }
}

function onMouseUp(e: MouseEvent) {
  const p = toCanvasCoords(e)
  if (p) mousePos.value = { ...p }

  if (!isDragging.value || !store.engine) {
    isDragging.value = false
    return
  }
  if (!p || !dragStart.value) {
    isDragging.value = false
    dragStart.value = null
    dragCurrent.value = null
    return
  }

  const dx = p.x - dragStart.value.x
  const dy = p.y - dragStart.value.y
  const dist = Math.sqrt(dx * dx + dy * dy)

  if (dist > 5) {
    const dragMult = Math.min(dist / 50, 2)
    const strength = store.interactionStrength * dragMult
    const vx = (dx / dist) * strength
    const vy = (dy / dist) * strength
    store.engine.applyDirectedImpulse(
      dragStart.value.x,
      dragStart.value.y,
      vx,
      vy,
      store.interactionRadius
    )
    ripples.value.push({
      x: dragStart.value.x,
      y: dragStart.value.y,
      radius: 5,
      maxRadius: store.interactionRadius,
      alpha: 0.6,
    })
  } else {
    store.engine.applyImpulse(p.x, p.y, store.interactionStrength, store.interactionRadius)
    ripples.value.push({
      x: p.x,
      y: p.y,
      radius: 5,
      maxRadius: store.interactionRadius,
      alpha: 0.6,
    })
  }

  _mouseUpHandled.value = true
  isDragging.value = false
  dragStart.value = null
  dragCurrent.value = null
}

function onMouseEnter(e: MouseEvent) {
  isMouseInside.value = true
  const p = toCanvasCoords(e)
  if (p) mousePos.value = p
}

function onMouseOver(e: MouseEvent) {
  isMouseInside.value = true
  const p = toCanvasCoords(e)
  if (p) mousePos.value = p
}

function onMouseLeave() {
  isMouseInside.value = false
  mousePos.value = null
  if (isDragging.value) {
    isDragging.value = false
    dragStart.value = null
    dragCurrent.value = null
  }
}

onMounted(() => {
  animate()
})

onUnmounted(() => {
  if (raf) cancelAnimationFrame(raf)
})
</script>

<template>
  <div class="relative">
    <canvas
      ref="canvas"
      :width="W"
      :height="H"
      class="rounded-lg border border-gray-700 cursor-crosshair w-full max-w-[800px] select-none"
      @click="onClick"
      @mousedown="onMouseDown"
      @mousemove="onMouseMove"
      @mouseup="onMouseUp"
      @mouseenter="onMouseEnter"
      @mouseover="onMouseOver"
      @mouseleave="onMouseLeave"
    />
  </div>
</template>
