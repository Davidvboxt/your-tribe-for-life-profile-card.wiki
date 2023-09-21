# Onze Wiki

## Analyseren 
In dit project moest ik voor het eerst werken met Prismic. Prismic is een framework dar marketeers de mogelijkheid geeft om pagina's snel vrij te geven en websitedoelen te bereiken. Lever een aangepaste paginabuilder die kan worden geïntegreerd in uw tech-stack.

Omdat ik nog niks van Prismic af wist leek het mij verstandig om te beginnen met het doorlezen van documentatie waarin uitgelegd staat wat Prismic is en wat de voordelen daaraan zijn. Het voegt bijvoorbeeld een aantal superkrachten toe aan mijn website, zoals beeldoptimalisatie, inhoudsversiebeheer, planning en gebruikersrechten.

Om Prismic te gebruiken moest ik het als eerste downloaden in mijn terminal. Dit deed ik volgens de stappenplan die werd uitgelegd in de documentaite van Prismic.

1. npm create svelte@latest

Met deze opdracht wordt een optie gevraagd om uw project een naam te geven. Daarna kunt u uw nieuw gemaakte SvelteKit-app openen.

2. npx @slicemachine/init@latest

Dit zorgt voor een nieuwe Prismic-repository (of laat u een bestaande specificeren).

## Ontwerpen
bijvoorbeeld: het maken van idee-schetsen, customer journey, breakdown chart, wireflows, navigatiestructuur en layout.

## Bouwen
Alle content die ik voor mijn visitekaartje gebruik creëer ik in de CMS-project van prismic. Daarin maak ik een img, titel en link aan die ik wil gebruiken voor mijn visite kaartje. De content daarvan benoem ik vervolgens in sveltkit. Die content moet ik vervolgens oproepen in mijn code. Dit deed ik met behulp van inspecteren, daarin kan ik namelijk in de console zien hoe ik bij de content terecht kom.

```js
<script>
	export let slice;
	import { SliceSimulator } from '@slicemachine/adapter-sveltekit/simulator';

	/** @type {import("@prismicio/client").Content.ImageSlice} */

	console.log(slice);

	/** @type {import("@prismicio/client").Content.MemberslistSlice} */
</script>

<section>
	<img src={slice.primary.image.url} alt="" />

	<p>{slice.primary.name[0].text}</p>

	<ul>
		<li>Functie: Student</li>
		<li>leefttijd: 23 jaar</li>
		<li>Geboorteplaats: Amstelveen</li>
	</ul>

	Bezoek mijn<a href={slice.primary.link.url}>Github</a>!
</section>
```

Deze pagina gebruikt de gegevens die ik uit Prismic heb opgehaald en worden gerenderd met Svelte-componenten.

Daarnaast heb ik een router van SvelteKit gebruikt om pagina's en navigatie tussen verschillende pagina's van mijn website mogelijk te maken.

```js
const routes = [
	{
		type: 'page',
		path: '/home'
	},
	{
		type: 'members',
		path: '/members'
	}
];

/**
 * Creates a Prismic client for the project's repository. The client is used to
 * query content from the Prismic API.
 *
 * @param {prismic.ClientConfig} config - Configuration for the Prismic client.
 */
export const createClient = (config = {}) => {
	const client = prismic.createClient(repositoryName, {
		routes,
		...config
	});

	return client;
};
```

## Integreren
bijvoorbeeld: publiceren, live zetten, uploaden naar de server, toevoegen in een bestaand systeem, ftp-en.
Testen - bijvoorbeeld: Unit testing (TDD), System test, User test, device lab test, A\B testing.
.