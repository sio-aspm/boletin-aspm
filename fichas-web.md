# Fichas para el buscador de ayudas de la web (22q13.org.es)

> El boletín no cambia: esto es un añadido. La tarea diaria solo **prepara** la ficha dentro de
> `clasificacion\AAAA-MM-DD.json`. Nunca entra en WordPress ni publica: las sube Claude en una sesión
> con la usuaria («sube las fichas»), en borrador, y se publican con su OK.

## Qué lleva ficha

Elementos de `afecta` o `conviene` que sean una ayuda que **pide la propia familia** y que esté
**en plazo o a punto de abrirse**: discapacidad, dependencia, educación especial, conciliación,
familia numerosa, productos de apoyo, vivienda adaptada o transporte. También las de ayuntamientos y
las que amplían plazo.

Sin ficha: subvenciones para entidades, empresas o ayuntamientos; empleo público; noticias; normas en
trámite; ayudas ya resueltas o cerradas; ayudas generales sin relación con lo anterior.

## Antes de escribirla

1. Comprueba si ya existe. Abre con WebFetch
   `https://22q13.org.es/wp-json/wp/v2/posts?categories=6,42,43,44&per_page=100&_fields=id,title`
   (añade `&page=2` si hay 100) y mira la lista de borradores del final de este archivo.
2. Si existe y cambia algo (cuantía, plazo, requisitos), pon `"actualiza": <id>` y solo los campos que
   cambian. Si no existe, la ficha completa.
3. Abre el texto oficial. Nada sale del titular. Si un dato no se puede comprobar, déjalo vacío y
   dilo en `"dudas"`.

## Formato: campo `ficha` dentro del elemento

```json
"ficha": {
  "titulo": "Nombre de la ayuda y año (Organismo)",
  "categoria": 44,
  "ambito": "Extremadura",
  "resumen": "Una o dos frases en lenguaje llano.",
  "plazo": "Hasta el …",
  "beneficiarios": "…",
  "requisitos": ["…", "…"],
  "cuantia": "…",
  "gastos": ["…"],
  "lugar": "…",
  "enlaces": [["Convocatoria (BOE nº …, fecha)", "https://…"]],
  "dudas": ""
}
```

Categorías: 6 dependencia, 42 conciliación, 43 ayudas técnicas y vivienda, 44 otras. Castellano, de
tú, frases cortas, sin emojis. «Síndrome de Phelan-McDermid», nunca «el Phelan». Solo fuentes oficiales.

## Borradores ya subidos, pendientes de publicar

Ninguno ahora mismo. Publicadas el 2026-12-16: 230690 a 230698.

| Id | Ayuda | Plazo |
|---|---|---|
