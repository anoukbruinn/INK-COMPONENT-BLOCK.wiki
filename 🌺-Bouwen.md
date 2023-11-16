## Framework

Ik ga mijn component maken met behulp van svelte.  Er werden door dit te dowloaden al mappen aangemaakt. In de map Src> Lib heb ik zelf een map aangemaakt van componenten. Hierin ga ik mijn component maken. 

***
### Mappenindeling
<img width="200" alt="Scherm­afbeelding 2023-11-16 om 21 41 36" src="https://github.com/anoukbruinn/INK-COMPONENT-BLOCK/assets/112856687/04fa52cc-fdf9-4623-b086-db1004f125bd">

### Responsive groottes 

Voor de desktop en mobile versie heb ik deze width gebruikt.

#### Desktop

```css

@media only screen and (min-width: 768px) { }

```
#### Mobile

```css

@media only screen and (max-width: 600px) {}

```

Ik ga voor dit component werken met html en css. Dit doe ik in hetzelfde bestand aan de hand van  ``` <style> </style> ```

## Component 

Het component heb ik op deze manier binnen kunnen laden in mijn homepage. 

Voordat ik deze kan plaatsen op mijn pagina moet ik hem eerst importeren. Dat doe je op deze manier. 

``` html 
<script>
	import Footer from '$lib/component/footer.svelte';
</script>
```

Daarna kan je heel simpel dit element toevoegen door als enige de naam hiervan neer te zetten. Zoals op deze manier hieronder. 

```html 

<script>
	import Footer from '$lib/component/footer.svelte';
</script>

<title>INK COMPONENT BLOCK</title>
<body>
	<Footer />
</body>

<style>
	body {
		background-color: #051a1a;
	}
</style>

```

 

