<script>
	import Scene from '#lib/scene/scene.svelte';
	import { Canvas } from '@threlte/core';
</script>

<div>
	<Canvas renderMode="manual">
		<Scene></Scene>
	</Canvas>
</div>

<style>
	div {
		height: 100%;
		background: #000;
	}
</style>
