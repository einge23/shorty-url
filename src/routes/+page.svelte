<script lang="ts">
  import { onMount } from 'svelte';
  import { fade } from 'svelte/transition';
  import GlassInput from '$lib/components/ui/glass-input.svelte';
  import GlassButton from '$lib/components/ui/glass-button.svelte';

  let url = $state('');
  let visible = $state(false);
  onMount(() => {
    requestAnimationFrame(() => (visible = true));
  });

  let shortenedUrl = $state('');

  async function handleSubmit() {
    shortenedUrl = '';
    console.log('handleSubmit clicked, url=', url);
    try {
      const response = await fetch('https://shorty-url.up.railway.app/api/v1/data/shorten', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: `"${url}"`
      });

      const data = await response.text().catch(() => null);

      if (!response.ok) {
        shortenedUrl = '';
        console.error('Shorten API error', data);
        return;
      }
  
      else {
        shortenedUrl = '';
      }

      if (typeof data === 'string') {
        shortenedUrl = data;
      }
    } catch (e) {
      console.error('Network error', e);
      shortenedUrl = '';
    }
  }
</script>

<div class="flex flex-col items-center justify-start min-h-screen pt-40 px-4">
  {#if visible}
    <h1 in:fade={{ duration: 600 }} class="text-5xl font-bold text-white mb-5">Shorten URLs Instantly</h1>

      <GlassInput name="url" bind:value={url}  placeholder="https://example.com" class="max-w-xl">
        <GlassButton type="button" class="ml-2" onclick={handleSubmit} >Submit</GlassButton>
      </GlassInput>

      {#if shortenedUrl.length > 0}
        <div in:fade={{ duration: 600 }} class="mt-6 p-4 bg-blend-luminosity bg-opacity-20 rounded-lg">
          <p class="text-white">Shortened URL:</p>
          <a href={shortenedUrl} class="text-blue-400 underline" target="_blank" rel="noopener noreferrer">{shortenedUrl}</a>
        </div>
      {/if}
    {/if}
</div>