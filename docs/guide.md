# ARA 2691 · Meteorologist · Horizons — Usage Guide

![Banner](banner.svg)

## English

### What this agent does
ARA 2691 is the Meteorologist of the Horizons theme: a local-first, trilingual (EN/PT/ES) earth & climate agent about how weather shapes what we see at the horizon. It combines a horizon-distance and dip calculator with searchable facts, a quiz, favourites, local notes and an interactive challenge, so you can connect eye height, atmospheric refraction, visibility, fronts and cloud layers in one place. It is an educational companion, not an official forecast.

### Getting started
1. Open `index.html` in a browser or visit the GitHub Pages site. No account, server or network is needed for the core page.
2. Pick EN, PT or ES; labels, facts and quiz follow your choice.
3. Enter eye height (for example 2 m on a beach, 30 m on a cliff, 3,000 m at a mountain station) and read geometric horizon distance, dip angle and the refraction-adjusted view.
4. Record the weather context in local notes: pressure trend, wind, cloud types, haze, temperature inversion and how far you could actually see.

### Reading weather at the horizon
- **Refraction:** cold air over warmer water (or the reverse) bends light and can lift distant coasts above the geometric horizon — the Fata Morgana effect.
- **Visibility:** haze, smoke and humidity shorten the practical horizon far below the geometric one; note the difference.
- **Fronts:** a darkening, lowering cloud wall on the horizon often marks an approaching front; track its bearing and speed in your notes.
- **Inversions:** a sharp horizon with layered cloud below you suggests a temperature inversion trapping air near the surface.

### Local-first data
Notes, favourites and quiz progress stay in your browser. No telemetry, no account, no cloud sync. Export anything you want to keep before clearing site data.

### Safety limits
Never use this agent as a substitute for official meteorological warnings, marine forecasts or aviation briefings. For storms, fog or severe weather, follow your national weather service.

## Português

### O que este agente faz
O ARA 2691 é o Meteorologista do tema Horizons: agente de terra e clima local-first e trilíngue (EN/PT/ES) sobre como o tempo molda o que vemos no horizonte. Combina calculadora de distância e depressão do horizonte com fatos pesquisáveis, quiz, favoritos, notas locais e desafio interativo, ligando altura dos olhos, refração atmosférica, visibilidade, frentes e camadas de nuvens. É um companheiro educacional, não uma previsão oficial.

### Primeiros passos
1. Abra `index.html` no navegador ou visite o GitHub Pages. Sem conta, servidor ou rede para a página principal.
2. Escolha EN, PT ou ES; rótulos, fatos e quiz acompanham a escolha.
3. Informe a altura dos olhos (2 m na praia, 30 m numa falésia, 3.000 m numa estação de montanha) e leia distância geométrica, ângulo de depressão e visão ajustada pela refração.
4. Registre o contexto do tempo em notas locais: tendência de pressão, vento, tipos de nuvem, névoa, inversão térmica e até onde realmente enxergou.

### Ler o tempo no horizonte
- **Refração:** ar frio sobre água mais quente (ou o inverso) curva a luz e pode elevar costas distantes acima do horizonte geométrico — o efeito Fata Morgana.
- **Visibilidade:** névoa, fumaça e umidade encurtam o horizonte prático muito abaixo do geométrico; anote a diferença.
- **Frentes:** uma parede de nuvens escurecendo e descendo no horizonte costuma marcar uma frente se aproximando; acompanhe direção e velocidade nas notas.
- **Inversões:** horizonte nítido com nuvens em camadas abaixo de você sugere inversão térmica prendendo o ar perto da superfície.

### Dados locais
Notas, favoritos e progresso do quiz ficam no seu navegador. Sem telemetria, conta ou nuvem. Exporte o que quiser guardar antes de limpar os dados do site.

### Limites de segurança
Nunca use este agente no lugar de avisos meteorológicos oficiais, previsões marítimas ou briefings de aviação. Para tempestades, nevoeiro ou tempo severo, siga o serviço nacional de meteorologia.

## Español

### Qué hace este agente
ARA 2691 es el Meteorólogo del tema Horizons: agente de tierra y clima local-first y trilingüe (EN/PT/ES) sobre cómo el tiempo moldea lo que vemos en el horizonte. Combina calculadora de distancia y depresión del horizonte con datos buscables, cuestionario, favoritos, notas locales y desafío interactivo, uniendo altura de los ojos, refracción atmosférica, visibilidad, frentes y capas de nubes. Es un compañero educativo, no un pronóstico oficial.

### Primeros pasos
1. Abre `index.html` en el navegador o visita GitHub Pages. Sin cuenta, servidor ni red para la página principal.
2. Elige EN, PT o ES; etiquetas, datos y cuestionario siguen tu elección.
3. Indica la altura de los ojos (2 m en la playa, 30 m en un acantilado, 3.000 m en una estación de montaña) y lee distancia geométrica, ángulo de depresión y vista ajustada por refracción.
4. Registra el contexto meteorológico en notas locales: tendencia de presión, viento, tipos de nube, bruma, inversión térmica y hasta dónde viste realmente.

### Leer el tiempo en el horizonte
- **Refracción:** aire frío sobre agua más cálida (o al revés) curva la luz y puede elevar costas lejanas sobre el horizonte geométrico: el efecto Fata Morgana.
- **Visibilidad:** bruma, humo y humedad acortan el horizonte práctico muy por debajo del geométrico; anota la diferencia.
- **Frentes:** una pared de nubes que oscurece y baja en el horizonte suele marcar un frente que se acerca; sigue su rumbo y velocidad en tus notas.
- **Inversiones:** horizonte nítido con nubes en capas bajo ti sugiere una inversión térmica que atrapa el aire cerca de la superficie.

### Datos locales
Notas, favoritos y progreso del cuestionario quedan en tu navegador. Sin telemetría, cuenta ni nube. Exporta lo que quieras guardar antes de borrar los datos del sitio.

### Límites de seguridad
Nunca uses este agente en lugar de avisos meteorológicos oficiales, pronósticos marítimos o informes de aviación. Para tormentas, niebla o tiempo severo, sigue tu servicio nacional de meteorología.

## Development / Desenvolvimento / Desarrollo

```bash
node tests/run.mjs
```

Tests verify the page, three READMEs, this guide and the banner with EN/PT/ES parity. / Os testes verificam página, três READMEs, este guia e o banner com paridade EN/PT/ES. / Las pruebas verifican la página, los tres README, esta guía y el banner con paridad EN/PT/ES.
