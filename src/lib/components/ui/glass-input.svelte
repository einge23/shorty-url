<script lang="ts">
  type InputType = 'text' | 'email' | 'url' | 'search' | 'password' | 'tel' | 'number';

  let {
    class: className = '',
    type = 'text' as InputType,
    placeholder = '',
    name = undefined,
    value = $bindable(),
    disabled = false,
    children = undefined,
    ...rest
  } = $props();
</script>

<div class={`glass-surface flex items-center gap-3 rounded-2xl px-3 py-2 w-full ${className}`}>
  <input
    type={type}
    class="bg-transparent outline-none w-full text-base placeholder:opacity-60"
    bind:value
    {placeholder}
    {name}
    disabled={disabled}
    {...rest}
  />

  {@render children?.()}
</div>
