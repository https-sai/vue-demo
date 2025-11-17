<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted, unref, nextTick } from 'vue'
import { useMotion } from '@vueuse/motion'
import { Home } from 'lucide-vue-next'

const BRACKET_PAD_DEFAULT = 6

export interface NavbarItem {
  id: string
  label: string
}

const props = withDefaults(defineProps<{
  items: NavbarItem[]
  theme?: 'light' | 'dark'
  showHomeButton?: boolean
  homeIcon?: any
  onHomeClick?: () => void
  bracketPadding?: number
  className?: string
  headerClassName?: string
  navClassName?: string
  itemClassName?: string
  activeItemClassName?: string
  hoverItemClassName?: string
  bracketColor?: string
  highlightColor?: string
  scrollOffset?: number
  scrollThreshold?: number
}>(), {
  theme: 'light',
  showHomeButton: true,
  homeIcon: undefined,
  bracketPadding: BRACKET_PAD_DEFAULT,
  className: '',
  headerClassName: '',
  navClassName: '',
  itemClassName: '',
  activeItemClassName: '',
  hoverItemClassName: '',
  bracketColor: undefined,
  highlightColor: undefined,
  scrollOffset: 8,
  scrollThreshold: 100
})

// Add a computed property for the icon component
const HomeIconComponent = computed(() => props.homeIcon || Home)

type Box = { x: number; y: number; w: number; h: number; ready: boolean }

const navRef = ref<HTMLElement | null>(null)
const wrapRef = ref<HTMLElement | null>(null)
const itemRefs = ref<Record<number, HTMLElement | null>>({})
const isScrollingProgrammatically = ref(false)
const isClicking = ref(false)
const active = ref(0)
const hoveredIndex = ref<number | null>(null)
const box = ref<Box>({
  x: 0,
  y: 0,
  w: 0,
  h: 0,
  ready: false
})
const offset = ref(0)

// Theme-based color classes
const isDark = computed(() => props.theme === 'dark')
const borderColor = computed(() => 
  isDark.value 
    ? 'border-white/50' 
    : props.bracketColor || 'border-black/50'
)
const textColor = computed(() => isDark.value ? 'text-white' : 'text-black')
const textMutedColor = computed(() => isDark.value ? 'text-white/70' : 'text-black/70')
const highlightBg = computed(() => 
  props.highlightColor 
    ? props.highlightColor 
    : isDark.value 
      ? 'bg-white/20' 
      : 'bg-blue-400/70'
)
const homeHoverBg = computed(() => isDark.value ? 'hover:bg-white/20' : 'hover:bg-blue-400/70')
const homeIconColor = computed(() => isDark.value ? 'text-white' : 'text-black')
const homeIconHoverColor = computed(() => 
  isDark.value 
    ? 'group-hover:text-black' 
    : 'group-hover:text-white'
)

// Motion for bracket animation
const bracketRef = ref<HTMLElement | null>(null)
const bracketMotion = useMotion(bracketRef, {
  initial: { opacity: 0, x: 0, y: 0, width: 0, height: 0 },
  transition: {
    type: 'spring',
    stiffness: 550,
    damping: 40,
    mass: 0.6
  }
})

// Motion for text scale animation
const textRefs = ref<Record<number, HTMLElement | null>>({})
const textMotions = ref<Record<number, any>>({})

const measure = () => {
  const nav = navRef.value
  const displayIndex = hoveredIndex.value !== null ? hoveredIndex.value : active.value
  const el = itemRefs.value[displayIndex] ?? null
  const hidden = !nav || (nav as HTMLElement).offsetParent === null
  
  if (!el || hidden) {
    box.value = { ...box.value, ready: false }
  } else {
    const n = nav.getBoundingClientRect()
    const r = el.getBoundingClientRect()
    const x = r.left - n.left - props.bracketPadding
    const y = r.top - n.top
    const w = r.width + props.bracketPadding * 2
    const h = r.height
    box.value = { x, y, w, h, ready: true }
  }
  const h = wrapRef.value?.offsetHeight ?? 0
  offset.value = h
}

let resizeObserver = null

onMounted(() => {
  measure()
  resizeObserver = new ResizeObserver(measure)
  if (wrapRef.value) resizeObserver.observe(wrapRef.value)
  if (navRef.value) resizeObserver.observe(navRef.value)
  Object.values(itemRefs.value).forEach((el) => el && resizeObserver.observe(el))
  window.addEventListener('resize', measure)
  
  // Initialize text motions after refs are set
  nextTick(() => {
    props.items.forEach((_, i) => {
      if (textRefs.value[i]) {
        textMotions.value[i] = useMotion(textRefs.value[i], {
          initial: { scale: 1 }
        })
      }
    })
  })
})

onUnmounted(() => {
  if (resizeObserver) resizeObserver.disconnect()
  window.removeEventListener('resize', measure)
})

// Watch for box changes to animate bracket
watch([box, () => box.value.ready], () => {
  if (box.value.ready && bracketRef.value) {
    bracketMotion.apply({
      x: box.value.x,
      y: box.value.y,
      width: box.value.w,
      height: box.value.h,
      opacity: 1
    })
  } else if (!box.value.ready && bracketRef.value) {
    bracketMotion.apply({
      opacity: 0
    })
  }
}, { immediate: true })

// Also watch hoveredIndex and active to trigger measure
watch([hoveredIndex, active], () => {
  measure()
})

// Watch for active/hover changes to animate text
watch([active, hoveredIndex], () => {
  props.items.forEach((_, i) => {
    const isActive = hoveredIndex.value === i || active.value === i
    const motion = textMotions.value[i]
    if (motion && textRefs.value[i]) {
      motion.apply({
        scale: isActive ? 0.93 : 1
      })
    }
  })
})

// Keyboard support: arrow keys cycle items
onMounted(() => {
  const onKey = (e: KeyboardEvent) => {
    if (e.key === 'ArrowRight') active.value = (active.value + 1) % props.items.length
    if (e.key === 'ArrowLeft') active.value = (active.value - 1 + props.items.length) % props.items.length
  }
  window.addEventListener('keydown', onKey)
  onUnmounted(() => window.removeEventListener('keydown', onKey))
})

// Track active section based on scroll position
onMounted(() => {
  const handleScroll = () => {
    if (isScrollingProgrammatically.value) {
      return
    }

    let newActive = 0

    if (window.scrollY < props.scrollThreshold) {
      newActive = 0
    } else {
      for (let i = props.items.length - 1; i >= 0; i--) {
        const section = document.getElementById(props.items[i].id)
        if (section) {
          const rect = section.getBoundingClientRect()
          if (rect.top <= window.innerHeight / 2 && rect.bottom >= 0) {
            newActive = i
            break
          }
        }
      }
    }

    if (newActive !== active.value) {
      active.value = newActive
      if (hoveredIndex.value !== newActive && hoveredIndex.value !== active.value) {
        hoveredIndex.value = null
      }
    }
  }

  window.addEventListener('scroll', handleScroll, { passive: true })
  handleScroll()
  onUnmounted(() => window.removeEventListener('scroll', handleScroll))
})

const scrollToId = (id: string) => {
  const target = document.getElementById(id)
  if (!target) return
  isScrollingProgrammatically.value = true
  const top =
    target.getBoundingClientRect().top +
    window.scrollY -
    (offset.value + props.scrollOffset)
  window.scrollTo({ top: Math.max(0, top), behavior: 'smooth' })
  setTimeout(() => {
    isScrollingProgrammatically.value = false
  }, 1000)
}

const scrollToTop = () => {
  if (props.onHomeClick) {
    props.onHomeClick()
  } else {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

const itemBase = computed(() => 
  `group relative inline-block overflow-hidden px-2 uppercase tracking-wider text-sm md:text-base transition-colors ${props.itemClassName}`
)

const setItemRef = (el: HTMLElement | null, index: number) => {
  if (el) {
    itemRefs.value[index] = el
  }
}

const handleMouseEnter = (i: number) => {
  if (!isClicking.value) {
    hoveredIndex.value = i
  }
}

const handleMouseLeave = (i: number) => {
  if (!isClicking.value && active.value !== i) {
    hoveredIndex.value = null
  }
}

const handleMouseDown = () => {
  isClicking.value = true
}

const handleMouseUp = () => {
  setTimeout(() => {
    isClicking.value = false
  }, 100)
}

const handleClick = (e: Event, i: number, id: string) => {
  e.preventDefault()
  isClicking.value = true
  active.value = i
  hoveredIndex.value = i
  setTimeout(() => {
    scrollToId(id)
    setTimeout(() => {
      isClicking.value = false
    }, 100)
  }, 0)
}
</script>

<template>
  <div
    :class="`fixed inset-x-0 top-0 z-[100] pt-[env(safe-area-inset-top)] pointer-events-none flex items-center justify-center ${className}`"
  >
    <div
      ref="wrapRef"
      class="pointer-events-auto p-4 w-full flex items-center justify-center"
    >
      <header
        :class="`w-fit border ${borderColor} rounded-2xl p-2 px-4 md:px-8 flex items-center justify-center backdrop-blur-sm ${headerClassName}`"
      >
        <button
          v-if="showHomeButton"
          @click="scrollToTop"
          :class="`group relative inline-flex items-center justify-center p-1 mr-0 md:mr-6 transition-colors ${homeHoverBg} rounded-[2px]`"
          aria-label="Home"
        >
          <HomeIconComponent
            v-if="showHomeButton"
            :class="`h-4 w-4 ${homeIconColor} ${homeIconHoverColor} transition-colors`"
          />
        </button>
        <nav
          ref="navRef"
          :class="`relative isolate hidden md:flex gap-3 md:gap-6 items-center ${navClassName}`"
          aria-label="Navigation"
        >
          <div
            v-if="box.ready"
            ref="bracketRef"
            class="pointer-events-none absolute z-20 flex items-center justify-between"
            style="width: 100%; height: 100%;"
          >
            <span :class="`tabular-nums select-none ${textColor}`">[</span>
            <span :class="`tabular-nums select-none ${textColor}`">]</span>
          </div>

          <button
            v-for="({ id, label }, i) in items"
            :key="id"
            :ref="(el) => setItemRef(el as HTMLElement, i)"
            :class="itemBase"
            @mouseenter="handleMouseEnter(i)"
            @mouseleave="handleMouseLeave(i)"
            @focus="handleMouseEnter(i)"
            @blur="handleMouseLeave(i)"
            @mousedown="handleMouseDown"
            @mouseup="handleMouseUp"
            @click="(e) => handleClick(e, i, id)"
          >
            <span class="relative inline-flex items-center">
              <span
                aria-hidden
                :class="`absolute inset-0 z-0 ${highlightBg} origin-left scale-x-0 group-hover:scale-x-100 group-focus-visible:scale-x-100 transition-transform duration-700 ease-out rounded-[2px] ${hoverItemClassName}`"
              />
              <span
                :ref="(el) => textRefs[i] = (el as HTMLElement)"
                :class="`relative z-10 inline-block ${
                  hoveredIndex === i || active === i
                    ? textColor
                    : textMutedColor
                } group-hover:text-white group-focus-visible:text-white ${
                  hoveredIndex === i || active === i
                    ? activeItemClassName
                    : ''
                }`"
              >
                {{ label }}
              </span>
            </span>
          </button>
        </nav>
      </header>
    </div>
  </div>
</template>

<style scoped>
/* Fallback styles if Tailwind isn't working */
.fixed {
  position: fixed;
}
.inset-x-0 {
  left: 0;
  right: 0;
}
.top-0 {
  top: 0;
}
.z-\[100\] {
  z-index: 100;
}
.pt-\[env\(safe-area-inset-top\)\] {
  padding-top: env(safe-area-inset-top);
}
.pointer-events-none {
  pointer-events: none;
}
.flex {
  display: flex;
}
.items-center {
  align-items: center;
}
.justify-center {
  justify-content: center;
}
.pointer-events-auto {
  pointer-events: auto;
}
.p-4 {
  padding: 1rem;
}
.w-full {
  width: 100%;
}
.w-fit {
  width: fit-content;
}
.border {
  border-width: 1px;
}
.rounded-2xl {
  border-radius: 1rem;
}
.p-2 {
  padding: 0.5rem;
}
.px-4 {
  padding-left: 1rem;
  padding-right: 1rem;
}
.backdrop-blur-sm {
  backdrop-filter: blur(4px);
}
.relative {
  position: relative;
}
.isolate {
  isolation: isolate;
}
.hidden {
  display: none;
}
.gap-3 {
  gap: 0.75rem;
}
.absolute {
  position: absolute;
}
.z-20 {
  z-index: 20;
}
.justify-between {
  justify-content: space-between;
}
.inline-block {
  display: inline-block;
}
.overflow-hidden {
  overflow: hidden;
}
.uppercase {
  text-transform: uppercase;
}
.tracking-wider {
  letter-spacing: 0.05em;
}
.text-sm {
  font-size: 0.875rem;
  line-height: 1.25rem;
}
.transition-colors {
  transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}
.inline-flex {
  display: inline-flex;
}
.p-1 {
  padding: 0.25rem;
}
.mr-0 {
  margin-right: 0;
}
.rounded-\[2px\] {
  border-radius: 2px;
}
.h-4 {
  height: 1rem;
}
.w-4 {
  width: 1rem;
}
.select-none {
  user-select: none;
}
.tabular-nums {
  font-variant-numeric: tabular-nums;
}

@media (min-width: 768px) {
  .md\:flex {
    display: flex;
  }
  .md\:gap-6 {
    gap: 1.5rem;
  }
  .md\:px-8 {
    padding-left: 2rem;
    padding-right: 2rem;
  }
  .md\:mr-6 {
    margin-right: 1.5rem;
  }
  .md\:text-base {
    font-size: 1rem;
    line-height: 1.5rem;
  }
}
</style>
