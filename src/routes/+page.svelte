<script lang="js">
	import welcome from '$lib/images/svelte-welcome.webp';
	import welcomeFallback from '$lib/images/svelte-welcome.png';
	import { hytaleAddy, mcVanAddy, ampAddy } from './links.js';


	var hytaleIP = hytaleAddy;
	var mcVanillaIP = mcVanAddy;
	var ampLink = ampAddy;

	// Function to copy text to the clipboard
	/**
	 * String to copy
	 * @param {string} str
	 * @returns {Promise<any>}
	 */
	async function copyText(str) {
		try {
			await navigator.clipboard.writeText(str)
			alert("Text copied to clipboard!")
		} catch (err) {
			console.error("Failed to copy text.: ", err)
		}
	} 
</script>

<svelte:head>
	<title>Home</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<section>
		<div class="container">
			<div class="card">
				<a class="widerPls" rel="external" href={ampLink} target="_blank"><button class="linkCard">AMP Dashboard</button></a>
			</div>
			<div class="card">
				<div class="linkLeft"><p>Hytale Server IP Address: </p></div>
				<div class="buttonRight"><button on:click={() => copyText(hytaleIP)}>{hytaleIP}<br><br><span class="smaller">Click to Copy Address</span></button></div>
			</div>
			<div class="card">
				<div class="linkLeft"><p>Minecraft Vanilla Server IP Address: </p></div>
				<div class="buttonRight"><button on:click={() => copyText(mcVanillaIP)}>{mcVanillaIP}<br><br><span class="smaller">Click to Copy Address</span></button></div>
			</div>
		</div>
</section>

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
	}

	.card {
		background-color: #3d3d3d;
		margin-bottom: 20px;
		height: 200px;
		text-align: center;
		vertical-align: middle;
		flex-grow: 4;
		width: 99%;
		display: flex;
		flex-direction: row;
		border-radius: var(--b-rad);
		/* border: 2px solid #3d3d3d; */
		box-shadow: 5px 5px 10px black;
	}

	.widerPls {
		width: 100%;
	}

	.card:hover {
		box-shadow: 1px 1px 2px black;
	}

	.container {
		display: flex;
		flex-direction: column;
		width: 90%;
		margin: 30px;
		border-radius: var(--b-rad);
		justify-content: center;
		align-items: center;
		overflow: hidden;
		margin: 20px;
		padding: 10px;
	}

	.linkLeft {
		width: 50%;
		border-top-left-radius: var(--b-rad);
		overflow: hidden;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.buttonRight {
		width: 50%;
		height: 90;
		align-items: center;
		justify-content: center;
		border-bottom-right-radius: var(--b-rad);
		overflow: hidden;
		margin: 10px;
		box-shadow: 5px 5px 10px black;

	}

	.buttonRight:hover {
		box-shadow: 1px 1px 2px black;

	}

	.linkCard {
		width: 100%;
		height: 100%;
		align-items: center;
		justify-content: center;
		display: flex;
		border-radius: var(--b-rad);
		overflow: hidden;
	}

	p {
		justify-content: center;
		display: block;
		align-items: center;
		border-radius: var(--b-rad);
		color: white;
	}

	button {
		width: 100%;
		height: 100%;
		border-radius: var(--b-rad);
		border-top-left-radius: var(--b-rad);
		border: none;
		background-color: #350B95;
		color: white;
	}

	button:hover {
		color: var(--color-theme-1);
	}

	div {
		border-radius: var(--b-rad);
		border: none;
		font-size: x-large;
	}

	.smaller {
		font-size: medium;
		color: white;
	}

</style>
