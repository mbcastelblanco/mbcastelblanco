<!-- ============================================================
     README de perfil · github.com/mbcastelblanco
     Cada sección va entre marcadores "SECCIÓN N" para pulirlas
     una a una. Puedes borrar o reordenar bloques completos.
     ============================================================ -->

<!-- ===================== SECCIÓN 0 · CABECERA ===================== -->
<div align="center">

# Hola, soy Marisin Castelblanco 👋

### AI Quality Assurance Engineer · QA de software y evaluación de LLMs

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=7C3AED&center=true&vCenter=true&width=620&lines=Evaluaci%C3%B3n+de+LLMs+y+RAG;Testing+con+pytest+y+checklists+de+QA;Agentes+de+IA+con+guardrails;18+a%C3%B1os+publicando+webs+y+tiendas+online" alt="Typing SVG" />

<a href="https://www.linkedin.com/in/marisin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://img.shields.io/badge/Madrid-Remoto%20%2F%20H%C3%ADbrido-555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Madrid · Remoto / Híbrido" />
<img src="https://img.shields.io/badge/4Geeks-AI%20Engineering%202026-1E40AF?style=for-the-badge" alt="4Geeks AI Engineering 2026" />

</div>

---

<!-- ===================== SECCIÓN 1 · SOBRE MÍ ===================== -->
## 🙋‍♀️ Sobre mí

Soy **Ingeniera Técnica en Informática** (título homologado en España) con **18 años de experiencia** publicando y manteniendo webs corporativas y tiendas online. Durante todo ese tiempo apliqué un proceso propio de verificación con checklist antes de cada lanzamiento: navegadores, dispositivos, rendimiento, SEO y contenido.

En 2026 he completado el programa de **AI Engineering de 4Geeks Academy**, donde he construido agentes de IA con RAG, guardrails y evaluación de alucinaciones, siempre acompañados de pruebas automatizadas.

Mi objetivo: **llevar el rigor de QA a productos basados en IA**, comprobando que un modelo responde bien, sabe decir "no lo sé" y no se deja manipular.

---

<!-- ===================== SECCIÓN 2 · QUÉ BUSCO ===================== -->
## 🎯 Qué busco

Puestos de **AI QA Engineer**, **evaluación de modelos de IA (LLM rater / evaluator)** o **QA de software y web**, en remoto o híbrido desde Madrid, en equipos donde pueda aportar método de testing y seguir aprendiendo de ingenieros con más experiencia.

---

<!-- ===================== SECCIÓN 3 · PROYECTO DESTACADO ===================== -->
## 🚀 Proyecto destacado: TrackFlow

<table>
<tr>
<td width="60%" valign="top">

**[TrackFlow · Proyecto con agentes](https://github.com/mbcastelblanco/TrackFlow-Proyecto-con-agentes)**

Monorepo del programa de AI Engineering sobre una **empresa de logística simulada** (EE. UU. y España). A lo largo de **25 entregables** construí sistemas, integraciones y agentes de IA que sustituyen trabajo manual: API de inventario, pipelines de datos, base de conocimiento RAG, un agente de atención al cliente con LangGraph, un servidor MCP con OAuth y una auditoría de seguridad completa.

</td>
<td width="40%" valign="top">

**En cifras**
- ✅ **1.328 tests** con pytest y CI en GitHub Actions
- 🎯 **Recall@3 del 100 %** (16/16) en la base RAG
- 🛡️ OWASP Top 10: **1/8 → 8/8** comprobaciones superadas
- 🔀 Integración por **pull requests** revisados

</td>
</tr>
</table>

**Lo que más me representa como QA de IA:**

- **Evaluación anti‑alucinación.** Medí la recuperación con 16 preguntas reales y 4 fuera de alcance y calibré un umbral de similitud (0,46): todas las válidas recuperan su fragmento correcto y ninguna fuera de alcance, así el agente reconoce cuándo no sabe.
- **Guardrails.** Filtros de entrada y salida frente a prompt injection, jailbreak, temas fuera de alcance y datos sensibles, con tests reproducibles de inyección.
- **Agente con herramientas reales.** Grafo LangGraph que combina RAG con datos en vivo de tickets e inventario a través de un servidor MCP protegido con OAuth.
- **Seguridad de IA.** Informe NIST CSF 2.0, inventario de IA, límites de llamadas al LLM y una guarda antes de cada llamada a herramientas.

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

---

<!-- ===================== SECCIÓN 4 · CÓMO ENTIENDO LA CALIDAD ===================== -->
## 🔍 Cómo entiendo la calidad

| Antes (web y e‑commerce) | Ahora (productos con IA) |
|---|---|
| Checklist previo a cada publicación: navegadores, dispositivos, Core Web Vitals, SEO | Conjuntos de preguntas de evaluación, casos fuera de alcance y umbrales medidos |
| Incidencias por tickets: reproducir, corregir y verificar | Tests automatizados con pytest y trazas de cada ejecución del agente |
| Comprobación completa tras cada migración de servidor | Pruebas de regresión en CI en cada pull request |
| Informes SEO periódicos (Search Console, Sistrix, SEMrush) | Métricas de recuperación y fidelidad de las respuestas |

---

<!-- ===================== SECCIÓN 5 · STACK TECNOLÓGICO ===================== -->
## 🛠️ Stack tecnológico

**IA y evaluación**

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" /> <img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge" /> <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge" /> <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge" /> <img src="https://img.shields.io/badge/Prompt%20Engineering-6B7280?style=for-the-badge" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />

**QA y testing**

<img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" /> <img src="https://img.shields.io/badge/Lighthouse-F44B21?style=for-the-badge&logo=lighthouse&logoColor=white" /> <img src="https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white" />

**Backend y datos**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /> <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /> <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" /> <img src="https://img.shields.io/badge/Prefect-024DFD?style=for-the-badge&logo=prefect&logoColor=white" /> <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" />

**Frontend**

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" /> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />

**Herramientas**

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />

**Web y analítica**

<img src="https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white" /> <img src="https://img.shields.io/badge/PrestaShop-DF0067?style=for-the-badge&logo=prestashop&logoColor=white" /> <img src="https://img.shields.io/badge/Search%20Console-458CF5?style=for-the-badge&logo=googlesearchconsole&logoColor=white" /> <img src="https://img.shields.io/badge/SEO%20t%C3%A9cnico-4B5563?style=for-the-badge" />

---

<!-- ===================== SECCIÓN 6 · OTROS PROYECTOS ===================== -->
## 📂 Otros proyectos

| Proyecto | Qué hace | Stack |
|---|---|---|
| [triage-queue](https://github.com/mbcastelblanco/triage-queue) | Cola de prioridad para el triaje de urgencias de un hospital: nivel de triaje y, dentro de cada nivel, orden de llegada | Python, `heapq`, CLI |
| [branch-queue](https://github.com/mbcastelblanco/branch-queue) | Gestor de turnos por servicio para una sucursal bancaria, con una cola FIFO por servicio y llamada al siguiente en O(1) | Python, `deque`, CLI |

---

<!-- ===================== SECCIÓN 7 · EXPERIENCIA ===================== -->
## 💼 Experiencia

**Diseñadora Web Senior** · Extra Software (Grupo BSG) · Madrid · *2008 – 2026*
- Publiqué y mantuve más de **50 webs corporativas y tiendas online** (WordPress, PrestaShop).
- Diseñé y apliqué un **proceso de test con checklist** previo a cada publicación.
- Gestioné incidencias de clientes por **tickets**: reproducción, corrección y verificación.
- Ejecuté **migraciones entre servidores** comprobando el funcionamiento completo tras cada cambio.

**Técnica / Analista de datos** · OPS/OMS, Organización Panamericana de la Salud · Panamá · *2002 – 2004*

---

<!-- ===================== SECCIÓN 8 · FORMACIÓN ===================== -->
## 🎓 Formación

- **2026** · AI Engineering, **4Geeks Academy** (21 módulos certificados)
- **1998** · Ingeniería Técnica en Informática, **Universidad Tecnológica de Panamá** (homologado en España, 2007)

---

<!-- ===================== SECCIÓN 9 · APRENDIENDO AHORA ===================== -->
<!-- PENDIENTE DE CONFIRMAR: dime qué estás estudiando ahora y lo ajusto -->
## 🌱 Ahora mismo estoy profundizando en

- Evaluación sistemática de LLMs (conjuntos de prueba, métricas de fidelidad)
- Testing de agentes de IA y seguridad frente a prompt injection
- Inglés técnico

---

<!-- ===================== SECCIÓN 10 · IDIOMAS ===================== -->
## 🌍 Idiomas

- Español · nativo
- Inglés · básico (A2), en formación

---

<!-- ===================== SECCIÓN 11 · CONTACTO ===================== -->
## 📫 Contacto

<a href="https://www.linkedin.com/in/marisin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<!-- Si quieres mostrar tu email, descomenta la línea siguiente:
<a href="mailto:TU_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
-->

---

<!-- ===================== SECCIÓN 12 · CIERRE ===================== -->
<div align="center">

**Gracias por pasar por mi perfil.** Si algún repositorio te resulta útil, una ⭐ siempre se agradece.

</div>
