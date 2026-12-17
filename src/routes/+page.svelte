<script lang="ts">
	import { fly } from 'svelte/transition';

	let animationState = $state(false);

	$effect(() => {
		animationState = true;
	});
</script>

{#if animationState}
	<div
		in:fly={{ y: 20, duration: 800 }}
		class="flex h-max w-full shrink-0 flex-col items-center justify-start p-5 md:w-140 md:justify-center lg:items-center"
	>
		<!-- logo  -->
		<div class="mb-5 flex h-auto w-full flex-col text-center">
			<div>
				<div class=" text-base font-semibold">Hey, I'm Aravinda</div>
			</div>
			<!-- <div class=" font-tlsans">Designer, Developer, Solopreneur and photography enthusiast.</div> -->
			<div class="text-cente text-sm text-neutral-800">
				Welcome to my island in this vast digital ocean.
			</div>
		</div>
		<!-- logo  -->

		<!-- Intro  -->
		<!-- <div class="text-center">Welcome to my island of ideas in this vast digital ocean.</div> -->
		<!-- Intro  -->
	</div>
{/if}
