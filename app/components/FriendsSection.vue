<script setup lang="ts">
interface Friend {
  name: string
  url: string
  description: string
  avatar: string
}

defineProps<{ friends: Friend[] }>()

const domain = (url: string) => {
  try {
    return new URL(url).hostname
  } catch {
    return url
  }
}
</script>

<template>
  <section id="friends" class="relative scroll-mt-20 py-28">
    <div class="shell">
      <SectionHeading index="04" code="FRIENDS" title="友链" note="互联网上相互照亮的角落。" />

      <div class="grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
        <a
          v-for="(friend, index) in friends"
          :key="friend.url"
          :href="friend.url"
          target="_blank"
          rel="noopener"
          class="reveal group relative flex items-start gap-5 overflow-hidden rounded-lg border p-6 transition-all duration-300 hover:-translate-y-1 hover:border-[var(--accent)]"
          :style="{
            borderColor: 'var(--line)',
            background: 'var(--surface)',
            animationDelay: `${index * 0.1}s`
          }"
        >
          <div
            class="pointer-events-none absolute inset-0 opacity-0 transition-opacity duration-300 group-hover:opacity-100"
            :style="{ background: 'radial-gradient(circle at top left, color-mix(in srgb, var(--accent) 12%, transparent), transparent 65%)' }"
            aria-hidden="true"
          />

          <div
            data-protected
            class="relative size-16 shrink-0 select-none overflow-hidden rounded-md border"
            :style="{
              borderColor: 'var(--line-strong)',
              backgroundImage: `url(${friend.avatar})`,
              backgroundSize: 'cover',
              backgroundPosition: 'center'
            }"
            role="img"
            :aria-label="friend.name"
            @contextmenu.prevent
            @dragstart.prevent
          >
            <span class="pointer-events-none absolute inset-0" aria-hidden="true" />
          </div>

          <div class="relative min-w-0 flex-1">
            <div class="flex items-center justify-between gap-3">
              <h3 class="truncate text-base font-semibold tracking-tight" :style="{ color: 'var(--ink)' }">
                {{ friend.name }}
              </h3>
              <UIcon
                name="i-lucide-arrow-up-right"
                class="size-4 shrink-0 transition-transform duration-300 group-hover:-translate-y-0.5 group-hover:translate-x-0.5"
                :style="{ color: 'var(--accent)' }"
              />
            </div>
            <p class="mt-2 text-sm leading-relaxed" :style="{ color: 'var(--ink-soft)' }">
              {{ friend.description }}
            </p>
            <span class="mono mt-4 block text-[10px] tracking-wider" :style="{ color: 'var(--ink-faint)' }">
              {{ domain(friend.url) }}
            </span>
          </div>
        </a>
      </div>
    </div>
  </section>
</template>
