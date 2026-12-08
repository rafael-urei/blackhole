<script>
	import { browser } from '$app/environment';
	import { T, useLoader, useTask, useThrelte } from '@threlte/core';
	import { interactivity } from '@threlte/extras';
	import { onDestroy } from 'svelte';
	import { Spring } from 'svelte/motion';
	import { SRGBColorSpace, TextureLoader, Vector2 } from 'three';
	import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
	import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';
	import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';
	import { OutputPass } from 'three/examples/jsm/postprocessing/OutputPass.js';

	interactivity();

	const { renderer, scene, camera, size } = useThrelte();

	const texture = useLoader(TextureLoader).load('/assets/neptune.webp', {
		transform: (tex) => {
			tex.colorSpace = SRGBColorSpace;
			tex.needsUpdate = true;
			return tex;
		}
	});

	const MAX_YAW = 1.57;
	const MAX_PITCH = 1.57;
	const SENSITIVITY = 0.006;

	const dragOffset = new Spring({ x: 0, y: 0 }, { stiffness: 0.2, damping: 2 });

	let isDragging = $state(false);
	let lastPointer = { x: 0, y: 0 };
	let baseRotationY = $state(0);

	function clamp(val, min, max) {
		return Math.max(min, Math.min(max, val));
	}

	function getClientCoords(e) {
		const src = e?.nativeEvent ?? e;
		return {
			x: src?.clientX ?? 0,
			y: src?.clientY ?? 0
		};
	}

	function handlePointerDown(e) {
		e.stopPropagation?.();
		isDragging = true;
		lastPointer = getClientCoords(e);
	}

	function handleWindowPointerMove(e) {
		if (!isDragging) return;
		const current = getClientCoords(e);
		const dx = current.x - lastPointer.x;
		const dy = current.y - lastPointer.y;
		lastPointer = current;

		const nextY = clamp(dragOffset.target.x + dx * SENSITIVITY, -MAX_YAW, MAX_YAW);
		const nextX = clamp(dragOffset.target.y + dy * SENSITIVITY, -MAX_PITCH, MAX_PITCH);
		dragOffset.target = { x: nextY, y: nextX };
	}

	function handleWindowPointerUp() {
		if (!isDragging) return;
		isDragging = false;
		dragOffset.target = { x: 0, y: 0 };
	}

	let composer = null;
	let bloomPass = null;
	let outputPass = null;
	let renderPass = null;
	let boundCamera = null;

	function setupComposer() {
		if (!browser || !renderer || !camera.current) return;

		if (!composer) {
			const w = $size.width || window.innerWidth || 1;
			const h = $size.height || window.innerHeight || 1;
			composer = new EffectComposer(renderer);
			composer.setSize(w, h);
			bloomPass = new UnrealBloomPass(new Vector2(w, h), 0.45, 0.4, 0.85);
			outputPass = new OutputPass();
		}

		if (boundCamera !== camera.current) {
			boundCamera = camera.current;
			composer.passes.length = 0;
			renderPass = new RenderPass(scene, camera.current);
			composer.addPass(renderPass);
			composer.addPass(bloomPass);
			composer.addPass(outputPass);
		}
	}

	$effect(() => {
		if (browser && camera.current) {
			setupComposer();
		}
	});

	$effect(() => {
		if (browser && composer && bloomPass) {
			const w = $size.width || 1;
			const h = $size.height || 1;
			composer.setSize(w, h);
			bloomPass.resolution.set(w, h);
		}
	});

	useTask((delta) => {
		if (!isDragging) {
			baseRotationY += delta * 0.25;
		}
		if (browser && composer && camera.current) {
			composer.render(delta);
		}
	});

	onDestroy(() => {
		composer?.dispose();
	});
</script>

<svelte:window
	onpointermove={handleWindowPointerMove}
	onpointerup={handleWindowPointerUp}
	onpointercancel={handleWindowPointerUp}
/>

<T.PerspectiveCamera
	makeDefault
	position={[3, 2, 3]}
	oncreate={(ref) => {
		ref.lookAt(0, 1, 0);
	}}
/>

<T.AmbientLight intensity={0.4} color="blue" />
<T.DirectionalLight position={[0, 10, 10]} intensity={3} />

<T.Mesh
	position.y={1}
	rotation.x={dragOffset.current.y}
	rotation.y={baseRotationY + dragOffset.current.x}
	onpointerdown={handlePointerDown}
>
	<T.SphereGeometry args={[1, 200, 200]} />
	<T.MeshStandardMaterial map={$texture} roughness={1} metalness={0} />
</T.Mesh>
