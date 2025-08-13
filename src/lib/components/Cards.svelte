<script lang="ts">
	import { text } from '@sveltejs/kit';

	const numbers = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K'];
	const symbols = ['♦', '♣', '♥', '♠'];
	let counter = $state(0);
	let currentSymbol = $state(symbols[0]);

	function handleCard() {
		counter += 1;
		if (counter === 13) {
			counter = 0;
		}
	}

</script>

<div
	class=" flex flex-col gap-5
"
>
	<div class="h-[700px] w-[500px] rounded-md bg-white text-black">
		<p class=" p-10 text-7xl">{numbers[counter]}</p>
		<button class="mt-28 w-full text-9xl text-red-600"> {currentSymbol} </button>
		<p class="mt-42 p-10 text-end text-7xl">{numbers[counter]}</p>
	</div>

	<div class="flex h-24 w-[500px] justify-between gap-4 text-black">
		{#each symbols as symbol, index}
			<button
				class={`to w-24 bg-gradient-to-br from-red-300 to-blue-800 text-6xl ${index % 2 === 0 ? 'text-red-500' : 'text-black'}`}
				onclick={() => (currentSymbol = symbol)}>{symbol}</button
			>
		{/each}
	</div>
	<button
		class="to m-auto w-[400px] bg-gradient-to-br from-red-300 to-blue-800 p-3 text-6xl text-black"
		onclick={handleCard}>Next Card</button
	>
</div>
