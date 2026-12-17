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
				<div class="font-tlserif text-3xl">Hey, I'm Aravinda</div>
			</div>
			<div class=" font-tlsans">Product Designer & Developer [UI/UX]</div>
		</div>
		<!-- logo  -->

		<!-- Intro  -->
		<div class="text-center">
			I design and develop digital products people actually enjoy using. Currently available for
			remote full-time roles and contract collaborations with companies and startups.
		</div>
		<!-- Intro  -->
	</div>
{/if}
