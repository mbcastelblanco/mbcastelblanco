<!-- ============================================================
     README de perfil · github.com/mbcastelblanco
     Cada sección va entre marcadores "SECCIÓN N" para pulirlas
     una a una. Puedes borrar o reordenar bloques completos.
     ============================================================ -->

<!-- ===================== SECCIÓN 0 · CABECERA ===================== -->
<div align="center">
  <a href="https://github.com/mbcastelblanco" target="_blank" rel="noopener noreferrer"><img src="https://komarev.com/ghpvc/?username=mbcastelblanco&label=Visitas%20al%20perfil&color=0A66C2&style=flat" alt="Visitas al perfil" /></a>
  <a href="#-qué-busco"><img src="https://img.shields.io/badge/ESTADO-BUSCANDO%20EMPLEO-22C55E?style=flat&labelColor=555555" alt="Buscando empleo" /></a>
  <a href="#-ahora-mismo-estoy-profundizando-en"><img src="https://img.shields.io/badge/MENTALIDAD-SIEMPRE%20APRENDIENDO-7C3AED?style=flat&labelColor=555555" alt="Siempre aprendiendo" /></a>
</div>

<a href="https://github.com/mbcastelblanco" target="_blank" rel="noopener noreferrer"><img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:06B6D4,50:7C3AED,100:0A66C2&text=Marisin%20Castelblanco&fontColor=ffffff&fontSize=46&fontAlignY=35&desc=AI%20Engineer%20%C2%B7%20Software%20Developer%20AI&descAlignY=58&descSize=20" width="100%" alt="Marisin Castelblanco · AI Engineer · Software Developer AI" /></a>

<div align="center">

**AI Engineer · Software Developer AI · Python · LangGraph · RAG (Qdrant) · MCP · QA**

<a href="#-sobre-mí"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1200&color=7C3AED&center=true&vCenter=true&width=640&lines=Agentes+de+IA+con+LangGraph;RAG+con+Qdrant+%2B+herramientas+MCP;Guardrails+y+evaluaci%C3%B3n+de+alucinaciones;Pruebas+automatizadas+con+pytest;18+a%C3%B1os+de+web+y+e-commerce" alt="Texto animado" /></a>

<a href="https://www.linkedin.com/in/marisin/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LINKEDIN-CONECTAR-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.marisin.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/WEB-MARISIN.COM-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Web personal" /></a>
<a href="#-qué-busco"><img src="https://img.shields.io/badge/MADRID-REMOTO%20%2F%20H%C3%8DBRIDO-555555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Madrid · Remoto / Híbrido" /></a>
<a href="https://4geeksacademy.com/es/programas-de-carrera/ingenieria-ia" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/4GEEKS-AI%20ENGINEERING%202026-1E40AF?style=for-the-badge" alt="4Geeks AI Engineering 2026" /></a>

</div>

---

<!-- ===================== SECCIÓN 1 · SOBRE MÍ ===================== -->
## 🙋‍♀️ Sobre mí

**AI Engineer** especializada en el diseño y desarrollo de **agentes de IA con LangGraph**, **RAG (Qdrant)**, **MCP**, guardrails, evaluación de alucinaciones y pruebas automatizadas en Python.

Tras completar el programa de **AI Engineering de 4Geeks Academy (2026)**, combino el desarrollo de soluciones de IA generativa con una base sólida como **Ingeniera Técnica en Informática** (título homologado en España) y **18 años** publicando y manteniendo plataformas web y e‑commerce bajo procesos estrictos de verificación y QA.

Perfil analítico, orientado al pensamiento crítico, la resolución de problemas y la fiabilidad en producción. Mi objetivo: **construir productos de IA que respondan con precisión, reconozcan cuándo no saben y resistan la manipulación.**

---

<!-- ===================== SECCIÓN 2 · QUÉ BUSCO ===================== -->
## 🎯 Qué busco

Puestos de **AI Engineer junior**, **Software Developer AI** o **AI QA / evaluación de LLMs**, en remoto o híbrido desde Madrid, en equipos donde pueda construir agentes y sistemas RAG fiables, aportar mi experiencia en calidad y seguir aprendiendo de ingenieros con más experiencia.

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

**Lo que construí y cómo lo validé:**

- **Agente de atención al cliente con LangGraph.** Grafo con estado explícito, checkpointing y trazas por ejecución, que decide entre la base de conocimiento (RAG), herramientas en vivo (tickets e inventario) o ambas.
- **Evaluación anti‑alucinación.** Medí la recuperación con 16 preguntas reales y 4 fuera de alcance y calibré un umbral de similitud (0,46): todas las válidas recuperan su fragmento correcto y ninguna fuera de alcance, así el agente reconoce cuándo no sabe.
- **Guardrails.** Filtros de entrada y salida frente a prompt injection, jailbreak, temas fuera de alcance y datos sensibles, con tests reproducibles de inyección.
- **Servidor MCP con OAuth.** 7 herramientas de incidencias e inventario expuestas por MCP, con mínimo privilegio y auditoría de cada llamada; el agente las consume como cliente MCP.
- **Workflow agéntico de RFP.** Recepción de PDFs, borradores por departamento con evaluadores y aprobación humana (*human‑in‑the‑loop*) con arbitraje de conflictos.
- **Tiempo real.** Chat con streaming de tokens por WebSocket (con cancelación y rehidratación) y notificaciones SSE.
- **Seguridad de IA.** Informe NIST CSF 2.0, inventario de IA, límites de llamadas al LLM y una guarda antes de cada llamada a herramientas.

<p>
<a href="https://www.python.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" /></a>
<a href="https://langchain-ai.github.io/langgraph/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" /></a>
<a href="https://qdrant.tech/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" /></a>
<a href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/MCP-000000?style=flat-square" /></a>
<a href="https://fastapi.tiangolo.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" /></a>
<a href="https://nextjs.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" /></a>
<a href="https://docs.pytest.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" /></a>
<a href="https://www.docker.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" /></a>
</p>

---

<!-- ===================== SECCIÓN 4 · CÓMO ENTIENDO LA CALIDAD ===================== -->
## 🔍 Mi diferencial: calidad de producción aplicada a la IA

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

<a href="https://langchain-ai.github.io/langgraph/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" /></a> <a href="#-proyecto-destacado-trackflow"><img src="https://img.shields.io/badge/RAG-7C3AED?style=for-the-badge" /></a> <a href="https://qdrant.tech/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge" /></a> <a href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge" /></a> <a href="#-proyecto-destacado-trackflow"><img src="https://img.shields.io/badge/Prompt%20Engineering-6B7280?style=for-the-badge" /></a> <a href="https://scikit-learn.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" /></a> <a href="https://huggingface.co/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /></a>

**QA y testing**

<a href="https://docs.pytest.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" /></a> <a href="https://github.com/features/actions" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" /></a> <a href="https://developer.chrome.com/docs/lighthouse" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Lighthouse-F44B21?style=for-the-badge&logo=lighthouse&logoColor=white" /></a> <a href="https://owasp.org/www-project-top-ten/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white" /></a>

**Backend y datos**

<a href="https://www.python.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /></a> <a href="https://fastapi.tiangolo.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" /></a> <a href="https://www.postgresql.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /></a> <a href="https://supabase.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" /></a> <a href="https://redis.io/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" /></a> <a href="https://pandas.pydata.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" /></a> <a href="https://www.prefect.io/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Prefect-024DFD?style=for-the-badge&logo=prefect&logoColor=white" /></a> <a href="https://docs.celeryq.dev/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" /></a>

**Frontend**

<a href="https://www.typescriptlang.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" /></a> <a href="https://nextjs.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" /></a> <a href="https://react.dev/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /></a> <a href="https://tailwindcss.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" /></a>

**Herramientas**

<a href="https://www.docker.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /></a> <a href="https://git-scm.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /></a> <a href="https://github.com/mbcastelblanco" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

**Web y analítica**

<a href="https://wordpress.org/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white" /></a> <a href="https://www.prestashop.com/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/PrestaShop-DF0067?style=for-the-badge&logo=prestashop&logoColor=white" /></a> <a href="https://search.google.com/search-console" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Search%20Console-458CF5?style=for-the-badge&logo=googlesearchconsole&logoColor=white" /></a> <a href="#-mi-diferencial-calidad-de-producción-aplicada-a-la-ia"><img src="https://img.shields.io/badge/SEO%20t%C3%A9cnico-4B5563?style=for-the-badge" /></a>

---

<!-- ===================== SECCIÓN 5B · TÉCNICAS QUE DOMINO ===================== -->
## 🧠 Técnicas que he aplicado

| Área | Técnicas |
|---|---|
| **Agentes** | Grafos con estado explícito (LangGraph), enrutado condicional, checkpointing, *human‑in‑the‑loop* con `interrupt()`, *fan‑out* de workers con `Send`, memoria episódica curada |
| **RAG** | Chunking semántico, embeddings, búsqueda vectorial en Qdrant, umbral de similitud calibrado, respuesta honesta "sin contexto" |
| **Herramientas** | *Tool calling* a través de MCP (Streamable HTTP), OAuth con `client_credentials`, mínimo privilegio y auditoría |
| **Fiabilidad y seguridad** | Guardrails de entrada y salida, defensa frente a prompt injection y jailbreak, OWASP Top 10, NIST CSF 2.0, *rate limiting* de llamadas al LLM |
| **Evaluación** | Recall@k, fidelidad de respuestas, evaluadores deterministas, tests de regresión en CI, validación cruzada y curva de aprendizaje |
| **ML y NLP** | Regresión con Random Forest, análisis de sentimiento con modelos preentrenados de Hugging Face, análisis de errores (falsos negativos) |
| **Datos y backend** | APIs REST con FastAPI y Pydantic, pipelines con Prefect, colas asíncronas con Celery y *dead‑letter queue*, telemetría, SSE y WebSocket |

---

<!-- ===================== SECCIÓN 6 · OTROS PROYECTOS ===================== -->
## 📂 Otros proyectos

| Proyecto | Qué hace | Stack |
|---|---|---|
| [sentiment-analysis-welovereviews](https://github.com/mbcastelblanco/sentiment-analysis-welovereviews) | Análisis de sentimiento de 500 reseñas con un modelo preentrenado: confirma que el texto respalda la media de 4,5★ y detecta que el 14 % de las reseñas de 4–5★ se queja del servicio. Incluye un análisis de los falsos negativos del modelo verificado con un experimento | Python, Hugging Face, Pandas, Jupyter |
| [triage-queue](https://github.com/mbcastelblanco/triage-queue) | Cola de prioridad para el triaje de urgencias de un hospital: nivel de triaje y, dentro de cada nivel, orden de llegada | Python, `heapq`, CLI |
| [branch-queue](https://github.com/mbcastelblanco/branch-queue) | Gestor de turnos por servicio para una sucursal bancaria, con una cola FIFO por servicio y llamada al siguiente en O(1) | Python, `deque`, CLI |

---

<!-- ===================== SECCIÓN 7 · EXPERIENCIA ===================== -->
## 💼 Experiencia

**Diseñadora Web Senior** · Extra Software (Grupo BSG) · Madrid · *2007 – 2026*
- **Liderazgo técnico y QA web:** creación, configuración y mantenimiento de más de **50 webs corporativas y tiendas online** (WordPress, PrestaShop) y gestión de servidores/VPS, con **checklists de verificación** previos a cada lanzamiento.
- **Incidencias y migraciones:** gestión de tickets de clientes (reproducir, corregir y verificar) y migraciones entre servidores comprobando el funcionamiento completo tras cada cambio.
- **SEO técnico y analítica:** auditorías de rendimiento, optimización orgánica y analítica con Sistrix, Semrush, Google Search Console y Google Analytics.
- **Visión de negocio:** piezas digitales, campañas y planes de marketing orientados a la conversión.

**Técnica / Analista de datos** · OPS/OMS, Organización Panamericana de la Salud · Panamá · *2002 – 2004*
- Operación de bases de datos en la plataforma propia de la organización, filtros e informes, y apoyo logístico a cursos y eventos.

---

<!-- ===================== SECCIÓN 8 · FORMACIÓN ===================== -->
## 🎓 Formación

- **2026** · AI Engineer, **4Geeks Academy** · Madrid (21 módulos certificados)
- **2024** · Máster en Diseño Web & IA (WordPress, Figma y Elementor), **Formadores IT**
- **2014 – 2016** · Postgrado en Marketing Digital y Comercio Electrónico, **EAE Business School** · Madrid
- **2011 – 2012** · Curso Superior de Community Manager y Comercio Electrónico, **Universidad Rey Juan Carlos** · Madrid
- **1995 – 1998** · Ingeniería Técnica en Informática de Gestión, **Universidad Tecnológica de Panamá** (homologado en España, 2007)

---

<!-- ===================== SECCIÓN 9 · APRENDIENDO AHORA ===================== -->
## 🌱 Ahora mismo estoy profundizando en

**Cursos en marcha**
- 🎓 **CS50 · Harvard University** (Python)
- 🌐 **Cisco Networking Academy**
- 🔄 **Metodología SCRUM** · Edutin Academy

**Y además**
- Agentes de IA más pequeños y completos, de principio a fin, para ampliar este portfolio
- Evaluación sistemática de LLMs y testing de agentes
- Inglés técnico

---

<!-- ===================== SECCIÓN 10 · IDIOMAS ===================== -->
## 🌍 Idiomas

- Español · nativo
- Inglés · básico (A2), en formación

---

<!-- ===================== SECCIÓN 11 · CONTACTO ===================== -->
## 📫 Contacto

<a href="https://www.linkedin.com/in/marisin/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/LINKEDIN-CONECTAR-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.marisin.com" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/WEB-MARISIN.COM-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Web personal" /></a>
<!-- Si quieres mostrar tu email, descomenta la línea siguiente:
<a href="mailto:TU_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
-->

---

<!-- ===================== SECCIÓN 12 · CIERRE ===================== -->
<div align="center">

**Gracias por pasar por mi perfil.** Si algún repositorio te resulta útil, una ⭐ siempre se agradece.

</div>

<a href="https://github.com/mbcastelblanco" target="_blank" rel="noopener noreferrer"><img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:06B6D4,50:7C3AED,100:0A66C2&section=footer" width="100%" alt="" /></a>
