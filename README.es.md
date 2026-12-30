<p align="center"><a href="README.md">Русский</a> · <a href="README.en.md">English</a> · <b>Español</b> · <a href="README.ca.md">Català</a></p>

<div align="center">

<a href="https://startupvisa.barcelona/es"><img src="https://startupvisa.barcelona/brand/logo-96.webp" width="72" height="72" alt="startupvisa.barcelona"></a>

# Alta de autónomo en España

Skill para ChatGPT, Claude y Codex de [startupvisa.barcelona](https://startupvisa.barcelona/es).<br>
Un asistente con control del navegador abre los portales, rellena los borradores y lleva cada formulario hasta la revisión final. Tú revisas y firmas.

### [Abrir ChatGPT con la consulta](https://chatgpt.com/?q=Ay%C3%BAdame%20a%20darme%20de%20alta%20como%20aut%C3%B3nomo%20en%20Espa%C3%B1a.%20Usa%20la%20skill%20del%20repositorio%20y%20lee%20SKILL.md%20y%20las%20referencias%20pertinentes.%20Usa%20el%20control%20del%20navegador%20o%20Computer%20Use%20para%20abrir%20los%20portales%20oficiales%2C%20rellenar%20los%20borradores%20y%20avanzar%20por%20tu%20cuenta.%20Preg%C3%BAntame%20solo%20lo%20que%20importe%20para%20el%20alta.%20Detente%20en%20la%20revisi%C3%B3n%20final%20antes%20de%20firmar%20o%20presentar%20cada%20formulario.%20Yo%20lo%20revisar%C3%A9%20y%20firmar%C3%A9.%0A%0Ahttps%3A%2F%2Fgithub.com%2Fdenya%2Fspain-autonomo-alta)

[Guía en español](https://startupvisa.barcelona/es/digital-nomad/autonomo-registration) · [Vídeo](https://www.youtube.com/watch?v=w7D51N3AeHI) · [Vídeo corto](https://www.youtube.com/shorts/twml7BSxKEg) · [Todos los vídeos](https://www.youtube.com/playlist?list=PLLeBWajSeh9E)

<a href="https://www.youtube.com/watch?v=w7D51N3AeHI"><img src="https://i.ytimg.com/vi/w7D51N3AeHI/maxresdefault.jpg" width="720" alt="Vídeo: cómo darse de alta como autónomo en España con residencia Digital Nomad, 2027"></a>

</div>

## Inicio

El botón de arriba abre ChatGPT con la consulta preparada. En Claude in Chrome, Cowork, Codex u otro asistente con Computer Use, pega tú la misma consulta:

```text
Ayúdame a darme de alta como autónomo en España. Usa la skill del repositorio y lee SKILL.md y las referencias pertinentes. Usa el control del navegador o Computer Use para abrir los portales oficiales, rellenar los borradores y avanzar por tu cuenta. Pregúntame solo lo que importe para el alta. Detente en la revisión final antes de firmar o presentar cada formulario. Yo lo revisaré y firmaré.

https://github.com/denya/spain-autonomo-alta
```

Inicia un asistente que pueda controlar el navegador: la consulta no activa ese modo. Para un chat sin acceso a GitHub, adjunta al mensaje el [ZIP](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.zip) o el [TXT en un solo archivo](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.txt).

## Quién hace qué

| Quién | Qué hace |
| --- | --- |
| **El asistente** | Abre las páginas oficiales de la AEAT e Importass, rellena los borradores del Modelo 036 y del alta en el RETA y comprueba el resultado |
| **Pregunta** | Solo lo que importa para el alta: a qué te dedicas, para quién, en qué provincia y desde qué fecha |
| **Se detiene** | En la revisión final, antes de firmar y presentar cada formulario |
| **Tú** | Te identificas en las sedes electrónicas, introduces tus datos personales y el IBAN, revisas, firmas y presentas |

El asistente ve el contenido de la pestaña que controla.

## Qué obtienes

1. **NUSS**, si aún no tienes número de la Seguridad Social.
2. **Modelo 036** en la AEAT con Censos WEB: IAE, IVA, IRPF, el justificante y el alta en el ROI cuando haga falta.
3. **Alta en el RETA** con Importass: CNAE, base de cotización, tarifa plana, mutua y la resolución de alta.

La skill también revisa el PDF de un borrador o de un 036 presentado y responde dudas sobre las casillas. No sirve para constituir una SL, las declaraciones trimestrales ni la contabilidad.

## Guías y vídeos

| Idioma | Guía | Vídeo | Shorts |
| --- | --- | --- | --- |
| Español | [startupvisa.barcelona/es](https://startupvisa.barcelona/es/digital-nomad/autonomo-registration) | [Ver](https://www.youtube.com/watch?v=w7D51N3AeHI) | [Short](https://www.youtube.com/shorts/twml7BSxKEg) |
| English | [startupvisa.barcelona](https://startupvisa.barcelona/digital-nomad/autonomo-registration) | [Watch](https://www.youtube.com/watch?v=R_SPlX_21JM) | [Short](https://www.youtube.com/shorts/KnVH3b8L-xY) |
| Русский | [startupvisa.barcelona/ru](https://startupvisa.barcelona/ru/digital-nomad/autonomo-registration) | [Смотреть](https://www.youtube.com/watch?v=i5dSg-8p4y4) | [Коротко](https://www.youtube.com/shorts/A-T5VU2OXKc) |

Todos los vídeos están en la [lista de YouTube](https://www.youtube.com/playlist?list=PLLeBWajSeh9E).

## Instalación

Para empezar desde el enlace no hay que instalar nada. Para tener la skill siempre a mano:

```bash
# Codex
git clone https://github.com/denya/spain-autonomo-alta ~/.agents/skills/spain-autonomo-alta

# Claude Code
git clone https://github.com/denya/spain-autonomo-alta ~/.claude/skills/spain-autonomo-alta
```

En Codex se invoca con `$spain-autonomo-alta` y en Claude Code con `/spain-autonomo-alta`. Para un chat sin acceso a GitHub, descarga el [ZIP](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.zip) o el [TXT](https://github.com/denya/spain-autonomo-alta/releases/latest/download/spain-autonomo-alta.txt) de la [última versión](https://github.com/denya/spain-autonomo-alta/releases/latest).

## Qué hay dentro

| Archivo | Para qué sirve |
| --- | --- |
| [SKILL.md](SKILL.md) | Por dónde empezar y cómo acompañar al solicitante |
| [references/browser.md](references/browser.md) | Trabajo en el navegador: qué rellena el asistente y dónde tomas tú el control |
| [references/alta-autonomo.md](references/alta-autonomo.md) | Referencia de casillas del 036 y del RETA con enlaces a la AEAT y la Seguridad Social |

Los archivos de la skill están en inglés. El asistente responde en tu idioma.

---

<div align="center">

<a href="https://startupvisa.barcelona/es"><img src="https://startupvisa.barcelona/brand/logo-96.webp" width="40" height="40" alt="startupvisa.barcelona"></a>

**[startupvisa.barcelona](https://startupvisa.barcelona/es)**<br>
Consultoría para permisos de residencia en España: nómadas digitales, emprendedores y familia.

[Español](https://startupvisa.barcelona/es) · [English](https://startupvisa.barcelona/) · [Русский](https://startupvisa.barcelona/ru) · [YouTube](https://www.youtube.com/playlist?list=PLLeBWajSeh9E)

</div>
