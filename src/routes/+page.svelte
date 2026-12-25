<script lang="ts">
	import { fly } from 'svelte/transition';

	let animationState = $state(false);

	$effect(() => {
		animationState = true;
	});
</script>

<div
	class="hide-scrollbar flex h-full flex-1 items-center justify-center overflow-y-auto bg-cover bg-center bg-no-repeat md:pb-0"
>
	{#if animationState}
		<div
			in:fly={{ y: 20, duration: 800 }}
			id="myDiv"
			class="flex h-max w-full shrink-0 flex-col items-start justify-start p-5 md:w-150"
		>
			<!-- logo  -->
			<div class=" mb-5 flex h-auto w-full flex-col">
				<div>
					<img src="/lib/assets/images/logo-markes.jpg" alt="" />
				</div>
				<div>
					<div class="font-timelesssans text-xl font-semibold">Hey, I'm Aravinda</div>
				</div>
				<div class=" italic">Product, Brand & Graphic Designer</div>
				<!-- <div class=" italic">Product • Brand • Graphic Designer</div> -->
			</div>
			<!-- logo  -->

			<!-- Intro  -->
			<div class=" mb-10 flex w-full flex-col justify-start gap-5">
				<div class="">
					Designing purposeful design systems, user interfaces, visual identities, and brand assets
					for modern products and growing teams. Currently available for remote freelance, full-time
					or contract collaborations.
				</div>
				<div class="flex flex-row flex-wrap">
					<a
						href="https://dribbble.com/aravinda"
						target="_blank"
						rel="noopener noreferrer"
						class="w-auto rounded-md border bg-neutral-950 px-4 py-2 text-[14px] text-white"
					>
						Dribbble Portfolio
					</a>
					<a
						href="https://casestudies.apranthilaka.workers.dev/"
						target="_blank"
						rel="noopener noreferrer"
						class="rounded-md border bg-neutral-950 px-4 py-2 text-[14px] text-white"
					>
						Case Studies (...updating)
					</a>
					<!-- <a
						href="https://monkworkstudio.com/"
						target="_blank"
						rel="noopener noreferrer"
						class="rounded-md border bg-neutral-950 px-4 py-2 text-[14px] text-white"
					>
						Design Studio (...updating)
					</a> -->
				</div>
			</div>
			<!-- Intro  -->
			<!-- main links  -->
			<div class=" flex h-auto w-full flex-row justify-start gap-5">
				<a
					href="mailto:apranthilaka@gmail.com,apranthilaka@outlook.com"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center text-[15px] text-neutral-950 hover:underline"
				>
					Get in contact
				</a>

				<a
					href="https://www.linkedin.com/in/aravindaprabath/"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center text-[15px] text-neutral-950 hover:underline"
				>
					LinkedIn
				</a>

				<a
					href="https://www.linkedin.com/in/aravindaprabath/"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center text-[15px] text-neutral-950 hover:underline"
				>
					LinkedIn
				</a>
				<a
					href="https://x.com/aravinda_work"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center text-[15px] text-neutral-950 hover:underline"
				>
					Twitter/X
				</a>
				<a
					href="https://unsplash.com/@aravindaprabath"
					target="_blank"
					rel="noopener noreferrer"
					class="flex items-center justify-center text-[15px] text-neutral-950 hover:underline"
				>
					Unsplash
				</a>
			</div>
			<!-- main links   -->
		</div>
	{/if}
</div>

<style>
	.hide-scrollbar {
		scrollbar-width: none; /* Firefox */
		-ms-overflow-style: none; /* old Edge/IE */
	}
	.hide-scrollbar::-webkit-scrollbar {
		display: none; /* Chrome, Safari, mobile browsers */
	}
</style>
