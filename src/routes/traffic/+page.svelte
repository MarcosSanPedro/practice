<script lang="ts">
	const lights = ['red', 'yellow', 'green'];
	let selectedLight = $state('red');
	let counter = $state(0);
	$effect(() => {
		const traficSwitcher = setInterval(() => {
			counter++;
			if (counter === 3) {
				counter = 0;
			}
			selectedLight = lights[counter];
		}, 1000);
		return () => clearInterval(traficSwitcher);
	});
</script>

<div class="mb-96 flex flex-col items-center">
	<div class="h-96 w-10 bg-blue-600"></div>

	<div class="flex flex-col items-center bg-teal-900 p-3">
		<div class=" flex h-96 w-72 flex-col items-center justify-center gap-2">
			<div
				class={` h-28 w-28 rounded-full hover:bg-red-300 ${selectedLight === 'red' ? 'bg-red-200' : 'bg-red-500'}`}
			></div>
			<div
				class={` h-28 w-28 rounded-full hover:bg-yellow-300 ${selectedLight === 'yellow' ? 'bg-yellow-200' : 'bg-yellow-500'}`}
			></div>
			<div
				class={` h-28 w-28 rounded-full hover:bg-green-300 ${selectedLight === 'green' ? 'bg-green-200' : 'bg-green-500'}`}
			></div>
		</div>
	</div>
</div>
