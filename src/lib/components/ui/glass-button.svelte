<script lang="ts">

  type ButtonType = 'button' | 'submit' | 'reset';

  let {
    class: className = '',
    type = 'button' as ButtonType,
    variant = 'default',
    size = 'md',
    disabled = false,
    ariaLabel = undefined,
    title = undefined,
    form = undefined,
    name = undefined,
    value = undefined,
    children = undefined,
    onclick,
    ...rest
  } = $props();
</script>

<button
  {onclick}
  type={type}
  disabled={disabled}
  class={`glass-surface inline-flex items-center justify-center gap-2 rounded-3xl transition-transform duration-300
    ${variant === 'muted' ? 'glass-muted bg-[color-mix(in oklab,var(--bg) 72%,transparent)] text-[--glass-text-muted]' : ''}
    ${variant === 'black' ? 'bg-[color-mix(in oklab,black 20%,transparent)] border-[color-mix(in oklab,var(--bg) 70%,black)] text-white' : ''}
    ${size === 'lg' ? 'px-6 py-3 text-base' : 'px-5 py-2 text-sm'}
    ${disabled ? 'opacity-50 cursor-not-allowed scale-100' : 'cursor-pointer hover:scale-110'}
    ${className}`}
  aria-label={ariaLabel}
  title={title}
  form={form}
  name={name}
  value={value}
  {...rest}
>
  {@render children?.()}
</button>