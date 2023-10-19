**# DESCRIPCIÓN DEL PROBLEMA**
 
Actualmente la empresa Eficiencia Organizacional carga de manera poco eficiente y organizada la información de sus actividades con los clientes, almacenando esta en Carpetas de Google Drive, Correo electrónico y principalmente Whatsapp duplicando en ocasiones los documentos para los clientes o no pudiendo encontrar ciertos documentos y teniendo problemas para las evidencias de las cuentas mensuales a los clientes. Además por este motivo, no se ha podido mostrar las actividades a potenciales clientes nuevos de una manera eficaz y organizada.

**ALCANCE GENERAL**
 
Desarrollar un aplicativo web en un servidor de web con lenguaje Java y que cuente con una base de datos para almacenar los datos de las actividades realizadas para los clientes actuales y facilitar su carga para los trabajadores de Eficiencia Organizacional.
Adicionalmente se desea que desde el aplicativo se pueda hacer una cotización preliminar para los clientes potenciales que ingresen a la página, esto basándose en sus requerimientos por nivel de riesgo, categoría y cantidad de trabajadores en el Sistema de Gestión de Seguridad y Salud en el Trabajo (SG-SST), en el Modelo Integrado de Planeación y Gestión (MIPG) y en plataformas de Gobierno Digital (GD), Seguridad Digital (SD) y Transparencia.
En el aplicativo se espera tener 4 roles los cuales serían el administrador que se encargará de registrar, eliminar y modificar clientes una vez firmado su contrato, el empleado de eficiencia que podrá montar, eliminar y modificar evidencias, cliente registrado el cual podra ver mas a detalle la evidencia relacionada con el y el último cliente no registrado el cual podrá visualizar la información de la empresa y básica de las evidencias, además este podrá hacer una cotización desde el aplicativo web. 

**ALCANCE ÁMBITO 2023-01**
 
Gestionar el funcionamiento de la cotización en el aplicativo web de Eficiencia Organizacional de manera que un cliente nuevo ingrese al aplicativo y pueda hacer un análisis preliminar del costo de su servicio basado en sus necesidades. Para el semestre 2023-01.
Los presentes Estándares Mínimos corresponden al conjunto de normas, requisitos y procedimientos de obligatorio cumplimiento de los empleadores y contratantes, mediante los cuales se establecen, verifican y controlan las condiciones básicas de capacidad técnico-administrativa y de suficiencia patrimonial y financiera indispensables para el funcionamiento, ejercicio y desarrollo de actividades en el Sistema de Gestión de SST. (Ministerio del Trabajo, 2022, página 1)
Basado en el documento anterior nos basamos para determinar cuántos son los estándares mínimos de cada empresa para determinar cuánto trabajo se debe realizar y cuanto puede costar este.

**ALCANCE ÁMBITO 2023-02**

Gestionar el usuario administrador para los empleados del área de TI de Eficiencia organizacional, aquí ellos podrán ir gestionando el avance de la gestión de los clientes.
Además, se habilitará el usuario para clientes actuales y empleados para que vayan viendo el avance de su gestión en porcentajes, y en el caso de los empleados cargar nuevas evidencias.

**ALCANCE ÁMBITO 2024-01**

Agregar la opción para cargar la documentación de cada proceso con evidencias, además se automatizará la generación de cuentas para cada entidad.

**OBJETIVO GENERAL**
 
Desarrollar un aplicativo web en el cual los trabajadores de Eficiencia Organizacional puedan montar sus evidencias de gestión. Esta después se podrá visualizar por los clientes nuevos y antiguos, ya sea para solicitar una cotización con la empresa por medio del aplicativo para los clientes viejos o para ver el avance de su contrato los clientes viejos.
 
**OBJETIVO ESPECÍFICO**
 
Analizar la documentación de SG-SST, MIPG y GD, SD Y transparencia en el año 2023 para estar al día con la normativa nacional y estimar el valor de una cotización.
Definir los roles que se van a integrar en el aplicativo web para cada usuario y sus permisos dentro del aplicativo.
Determinar los requisitos para el correcto funcionamiento del aplicativo web, basado en los requisitos de Eficiencia Organizacional.
Componer de manera correcta la base de datos para el manejo de las evidencias dentro del aplicativo Web.

**MÓDULOS**

Módulo de cotización: En este módulo los clientes no registrados podrán realizar una cotización preliminar ingresando ciertas características de su empresa o entidad y que servicios de Eficiencia Organizacional requieren, ya sea SGSST, MIPG y/o GD, SD y Transparencia.
Módulo de registros de cliente: En este módulo el departamento de TI se encargará de registrar, modificar y eliminar a los nuevos y antiguos clientes en la base de datos de la empresa según lo requerido por la alta dirección.
Módulo de registros de empleado: En este módulo el departamento de TI se encargará de registrar a los empleados en la base de datos de la empresa especificando el área a la que pertenece y algunos datos de contacto.
Módulo de registro de actividades: En este módulo los empleados y administradores podrán registrar, modificar y eliminar sus actividades o evidencias relacionándolas con cada cliente en el aplicativo web.
Módulo de visualización de actividades: En este módulo los clientes ya registrados podrán visualizar las evidencias relacionadas con el con detalles importantes.

**REGLAS DEL NEGOCIO**

Un cliente puede más de una cotización.
Solo el usuario con rol administrador podrá registrar clientes y empleados.
Solo los usuarios con rol administrador o empleado podrán registrar evidencias.
Solo los clientes registrados podrán ver la fecha y documentos relacionados a su evidencia.
Un cliente registrado no podrá ver el detalle de la evidencia de otro cliente.
Cada cliente tendrá solo un usuario independientemente de cuántos contratos tenga.

**REQUISITOS FUNCIONALES**
 
* Que la barra de navegación ingrese a la pestaña seleccionada.
*  
* Al dar clic a la imagen (conoce más sobre nosotros) aparecerá una pestaña con la descripción de la empresa.
*  
* Al dar clic en cotización aparece una pestaña con un formulario donde se le hará la valoración aproximada sobre la cotización de la empresa.
*  
* La página tendrá un inicio de sesión para las empresas registradas.
*  
* Al dar clic al botón evaluar, se captura la información y podrá ver el resultado de la cotización.
*  
* Al dar clic al botón de asesoramiento, se le agendará una cita con la persona encargada del área de asesoramiento.
 
**REQUISITOS NO FUNCIONALES**
 
* Seguridad
* Escalabilidad
* Usabilidad
* Eficiencia
* Adaptabilidad



