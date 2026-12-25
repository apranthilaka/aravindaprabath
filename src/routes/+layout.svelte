<script lang="ts">
	import './layout.css';
  import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<div
	class="font-timelesssans flex h-screen w-full flex-col items-center justify-center overflow-hidden bg-white text-base text-neutral-950"
>
	{@render children()}
</div>
