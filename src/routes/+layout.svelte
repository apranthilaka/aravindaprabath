<script lang="ts">
	import './layout.css';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<main class="flex h-screen w-full items-center justify-center bg-white text-neutral-950">
	{@render children()}
</main>
