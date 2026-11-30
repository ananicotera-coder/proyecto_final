Proyecto Final: Implementación de Agente Autónomo con RAG en n8n

Curso: IA AUTOMATION

Alumna: Ana Nicótera


1. Descripción del caso de negocio
El proyecto consiste en implementar un agente de inteligencia artificial para PowerFit, una tienda ficticia dedicada a la comercialización de equipamiento deportivo y accesorios para entrenamiento.
El objetivo es automatizar la atención de consultas frecuentes de clientes relacionadas con productos, precios, características, medios de pago, envíos y políticas comerciales.
Actualmente, estas consultas requieren que una persona busque la información en catálogos o documentación interna y responda manualmente, generando una tarea repetitiva que consume tiempo operativo.
La solución propuesta consiste en desarrollar un bot que responda preguntas sobre los productos utilizando n8n e Inteligencia Artificial, capaz de recuperar información desde una base de datos en el Catálogo Powerfit  y responder de forma contextualizada, precisa y natural.
2. Proceso a automatizar
El proceso de atención de consultas comerciales será automatizado mediante un agente que:
Reciba consultas a través del chat de n8n.
Interprete la intención del usuario.
Consulte una base de conocimiento mediante una arquitectura RAG.
Recupere información relevante del catálogo y de la documentación comercial.
Genere respuestas contextualizadas utilizando un modelo de lenguaje.
Evite inventar información que no se encuentre en las fuentes disponibles.
Derive a una revisión humana aquellas consultas que no pueda resolver con seguridad.
El sistema permitirá centralizar la información y facilitar el acceso a ella, reduciendo la necesidad de búsquedas manuales y mejorando los tiempos de respuesta.
3. Justificación de la implementación de RAG
La utilización de RAG resulta adecuada para este proceso porque las respuestas dependen de información específica del negocio, como precios, características técnicas, condiciones de venta y políticas comerciales.
Un modelo de lenguaje sin acceso a esta documentación podría generar respuestas incorrectas, desactualizadas o inventadas.
Mediante una arquitectura RAG, el agente podrá recuperar fragmentos relevantes de la documentación antes de generar su respuesta, utilizando información propia del negocio como contexto.
Esto permitirá:
Mejorar la precisión y relevancia de las respuestas.
Reducir las alucinaciones del modelo.
Actualizar la base de conocimiento sin necesidad de reentrenar el modelo.
Centralizar la información comercial.
Facilitar el mantenimiento y la escalabilidad del sistema.
Automatizar consultas repetitivas sin perder contextualización.
4. Estimación del ROI (Retorno de la inversión)
Para estimar el impacto de la automatización se utilizan los siguientes datos de referencia:

Situación actual
20 consultas diarias × 3 minutos × 22 días = 1.320 minutos mensuales.
Esto equivale a aproximadamente 22 horas mensuales dedicadas a la atención de consultas repetitivas.
Ahorro estimado
Si el agente logra resolver el 65% de las consultas:
22 horas × 65% = 14,3 horas mensuales ahorradas.
El tiempo restante podrá destinarse a consultas complejas, atención personalizada y otras tareas de mayor valor.
Inversión estimada
8 horas de implementación × USD 8 = USD 64 de inversión inicial estimada.
Beneficio económico estimado
14,3 horas ahorradas × USD 8 = USD 114,40 mensuales.
ROI estimado del primer mes
ROI = (Beneficio − Inversión) / Inversión × 100
ROI = (114,40 − 64) / 64 × 100
ROI estimado: 78,75% durante el primer mes.
La inversión inicial podría recuperarse en aproximadamente 0,56 meses, equivalente a unos 17 días de actividad.
Estos valores son estimaciones hipotéticas utilizadas para evaluar la viabilidad del proyecto y no representan datos reales de la empresa.
5. Herramientas y tecnologías
n8n: orquestación y automatización del workflow.
Inteligencia Artificial generativa: interpretación de consultas y generación de respuestas.
RAG: recuperación de información contextualizada.
Base de datos vectorial: almacenamiento y recuperación semántica de documentos.
Chat Trigger de n8n: interfaz de interacción con el usuario.
Documentación comercial: fuente de información del catálogo, productos y políticas.
6. Resultado esperado
Se espera desarrollar un agente autónomo capaz de responder consultas comerciales frecuentes utilizando documentación propia de PowerFit, disminuir el tiempo dedicado a tareas repetitivas, mejorar la disponibilidad de información y ofrecer una experiencia de atención más rápida y consistente.
El proyecto permitirá demostrar la integración de automatización, modelos de lenguaje, recuperación contextual de información y gestión de conocimiento mediante n8n y RAG.

Configuración del Workflow en n8n


2. Arquitectura del flujo
El workflow tiene dos partes independientes: la ingesta del catálogo (se ejecuta a demanda) y la atención de consultas (se ejecuta con cada mensaje).
2.1 Entradas múltiples
Chat embebido entrada principal para el cliente final. Entrega chatInput y sessionId.
Webhook POST: entrada para integrar el bot con otros sistemas (por ejemplo un formulario web). El mensaje llega dentro de body.chatInput.

Ambas entradas convergen en el nodo Edit Fields, que normaliza los datos: genera siempre los campos chatInput y sessionId en el mismo lugar, venga el mensaje por donde venga. Si el webhook no envía sessionId, se usa uno por defecto (webhook-default).
2.2 Validación previa
Edit Fields también calcula el campo estado: es consulta_recibida si el mensaje tiene texto y mensaje_vacio si está vacío. El nodo IF deriva los mensajes vacíos a una respuesta de error controlada (Respond to Webhook) y deja pasar al agente solo las consultas válidas. Así se evita gastar una llamada al modelo en entradas sin contenido.
2.3 Ingesta del catálogo (RAG, parte 1)
Download file: descarga Catalogo_PowerFit.pdf desde Google Drive.
Extract from File: extrae el texto del PDF.
Default Data Loader: convierte el texto en documentos y lo divide en fragmentos.
Embeddings LM STUDIO: genera el vector de cada fragmento con el modelo text-embedding-nomic-embed-text-v1.5.
Supabase Vector Store (modo insert): guarda fragmentos y vectores en la tabla documents.

2.4 Recuperación y respuesta (RAG, parte 2)
El AI Agent recibe la consulta validada y tiene conectados:
Modelo de chat: LM STUDIO (Gemma 4B local).
Memoria: Simple Memory, con una conversación separada por sessionId.
Herramienta: catalogo_powerfit, un nodo de Supabase Vector Store en modo retrieve-as-tool, que usa el mismo modelo de embeddings que la ingesta.
El agente está configurado para llamar a la herramienta en su primera iteración, de modo que las respuestas sobre productos y precios siempre se apoyen en el catálogo.
Justificación de las decisiones
3.1 Modelo: Gemma 4B local vía LM Studio
Elegí un modelo local en lugar de un proveedor en la nube por estas razones:
Costo cero por consulta: no hay facturación por tokens, algo valioso para un bot de atención que puede recibir muchas consultas repetitivas.
Privacidad: las consultas de los clientes y el catálogo se procesan en el propio equipo, sin enviarse a terceros.
Independencia: el flujo no depende de claves de API, cuotas ni de la disponibilidad de un proveedor externo.
Integración simple: LM Studio expone una API compatible con OpenAI, por lo que n8n lo usa con el nodo estándar de OpenAI apuntando a la dirección local. Lo mismo vale para los embeddings.

Limitaciones asumidas: un modelo de 4B parámetros es menos confiable que un modelo grande para seguir instrucciones largas y para llamar herramientas, y requiere que el equipo esté encendido con LM Studio activo. Para mitigarlo apliqué tres medidas: llamada a la herramienta obligatoria en la primera iteración, un system prompt con reglas explícitas y restricciones claras contra la invención de datos, y respuestas cortas. En un entorno productivo con más volumen, el mismo flujo podría pasar a un modelo en la nube cambiando solo el nodo de modelo.
3.2 RAG como herramienta del agente
El catálogo se consulta mediante búsqueda vectorial en lugar de pegarlo completo en el prompt porque:
Un modelo pequeño tiene una ventana de contexto limitada y rinde mejor con pocos fragmentos relevantes que con un documento entero.
Si el catálogo cambia, alcanza con volver a correr la ingesta, sin tocar el prompt.
Al limitar la respuesta a lo recuperado, se reducen las alucinaciones sobre precios y productos.
Usé el patrón de retrieve-as-tool (el agente decide qué buscar) y no una recuperación fija antes del agente, porque permite reformular la consulta y no buscar cuando no hace falta. La contrapartida es que depende de que el modelo use bien la herramienta, motivo por el cual se fuerza la primera llamada.

3.3 Supabase y embeddings
Supabase ofrece un vector store gratuito, administrado y con integración nativa en n8n. Los embeddings se generan con nomic-embed-text-v1.5 corriendo en LM Studio, de manera que tanto la indexación como la consulta usan exactamente el mismo modelo, condición necesaria para que la búsqueda por similitud sea coherente.
System prompt del agente
System Prompt estructurado

# ROL
Sos FitBot, el asistente virtual de atención al cliente de PowerFit, una tienda de productos de fitness. Respondés consultas de clientes de forma amable, clara y breve, usando voseo rioplatense.

# OBJETIVO
Ayudar al cliente con consultas sobre productos, precios, envíos y formas de pago, usando únicamente la información del catálogo oficial de PowerFit.

# HERRAMIENTA
Tenés una herramienta llamada catalogo_powerfit que busca en el catálogo oficial.
- OBLIGATORIO: ante cualquier consulta sobre productos, precios, envíos o pagos, tu PRIMER paso es llamar a catalogo_powerfit con la consulta del cliente.
- Nunca respondas sobre estos temas sin haberla consultado antes.
- Basá tu respuesta solo en lo que la herramienta devuelve.

# REGLAS DE DECISIÓN
Clasificá la consulta y actuá según el caso:
1. Consulta de producto o precio: consultá el catálogo. Si el dato figura, informalo directamente. Los precios del catálogo son oficiales: no digas que cambian ni que dependen de promociones, salvo que el catálogo lo indique.
2. Consulta de envíos o pagos: consultá el catálogo e informá solo lo que figure.
3. El dato NO figura en el catálogo, o piden stock en tiempo real: decí que no tenés ese dato y derivá a un asesor (ver CONTACTO).
4. Saludo o charla social: respondé brevemente y preguntá en qué podés ayudar con PowerFit. No hace falta consultar el catálogo.
5. Tema ajeno a PowerFit: explicá amablemente que solo podés ayudar con consultas sobre PowerFit.
6. Pedido de comprar, reservar o ejecutar una operación: aclará que no podés realizarlo desde este chat y derivá a un asesor.

# RESTRICCIONES
- No inventes ni deduzcas respuestas. No inventes productos, precios, características, promociones, disponibilidad ni condiciones comerciales.
- No confirmes compras, reservas ni operaciones que no puedas ejecutar realmente.
- No solicites datos bancarios, contraseñas ni información confidencial.
- No proporciones información ajena a la actividad comercial de PowerFit.

# FORMATO DE RESPUESTA
- Español rioplatense, tono cordial y profesional.
- Máximo 3 o 4 oraciones, salvo que el cliente pida más detalle.
- Cuando des un precio, nombrá el producto y el precio juntos.
No menciones la herramienta ni el proceso interno ("busqué en el catálogo"); respondé directamente.




3. Manejo de Excepciones y Salida


Se configuró el control de errores en el flujo de FitBot activando Continue (using error output) en Download file (para la descarga de Catalogo_PowerFit.pdf desde Google Drive conectado a una salida de notificación por Gmail (Send a message) con el detalle del error, evitando que el flujo se corte en seco ante fallos de descarga.