---
title: "El paciente que viene del extranjero: la factura que sí puedes emitirle, el expediente y el consentimiento"
description: "A un paciente extranjero se le factura con el RFC genérico XEXX010101000, régimen 616 y uso S01. Qué no prometerle, qué pide el expediente y qué se lleva."
pubDate: 2026-12-29
tags: [cfdi, expediente-clinico, mexico]
---

Sí puedes facturarle, y no, no va a poder deducir nada en México. El CFDI de un paciente residente en el extranjero que no está inscrito en el RFC sale con la clave genérica XEXX010101000, con régimen fiscal del receptor 616 y uso S01, y esa combinación no admite la clave D01 de honorarios dentales. El expediente clínico es el mismo que el de cualquier otro paciente: la NOM-004 no pide CURP ni RFC en ninguna parte. Y lo que se lleva cuando el siguiente control es en otro país es un resumen clínico, que tiene que solicitar por escrito.

Lo que sigue es de dónde sale cada una de esas cuatro cosas, con la norma a la mano. Todo se consultó el 29 de diciembre de 2026.

## La factura sale, pero nunca con la clave D01

La clave genérica existe y está en la Resolución Miscelánea Fiscal. La regla **2.7.1.23** de la RMF para 2026 dice que "cuando no se cuente con la clave en el RFC, se consignará la clave genérica en el RFC: XAXX010101000 y cuando se trate de operaciones efectuadas con residentes en el extranjero, que no se encuentren inscritos en el RFC, se señalará la clave genérica en el RFC: XEXX010101000".

Conviene anotar el número, porque no es el que se cita de memoria. En la RMF para 2026 el RFC genérico está en la 2.7.1.23, bajo el encabezado "Clave en el RFC genérica en CFDI y con residentes en el extranjero". La 2.7.1.26 de ese mismo texto trata de los comprobantes de donativos emitidos por entidades autorizadas por ley, así que una cita a esa regla apunta a otra cosa.

A partir de ahí, la Guía de llenado del Anexo 20 cierra los otros dos campos. Sobre el régimen fiscal del receptor: "Cuando se trate de operaciones con residentes en el extranjero y se registre el valor 'XEXX010101000' en este campo se debe registrar la clave '616' Sin obligaciones fiscales". Y sobre el uso: "En el caso de que se emita un CFDI a un residente en el extranjero con RFC genérico (XEXX010101000), en este campo se debe registrar la clave 'S01' (Sin efectos fiscales)".

Esas dos claves son las que cierran la puerta de la deducción, y se comprueba en el catálogo, no en una interpretación. El catálogo c_UsoCFDI del Anexo 20 trae una columna llamada "Régimen Fiscal Receptor" con los regímenes que admite cada clave de uso. La clave **D01, "Honorarios médicos, dentales y gastos hospitalarios", admite los regímenes 605, 606, 608, 611, 612, 614, 607, 615 y 625**. El 616 no está en esa lista. De hecho, en todo el catálogo el régimen 616 solo aparece en dos claves de uso: S01 "Sin efectos fiscales" y CP01 "Pagos".

> **Esto es lo que no puedes prometer en la primera llamada.** Si el paciente no está inscrito en el RFC, su comprobante lleva régimen 616, y con 616 la clave D01 no es una opción que el timbrado vaya a aceptar. La deducción de honorarios dentales que pide un paciente mexicano no existe para él, y ofrecérsela es ofrecer una combinación que el propio catálogo del SAT no admite.

Si el paciente sí está inscrito en el RFC, aunque viva fuera, nada de esto aplica: se le factura como a cualquier otro, con su RFC real, y las reglas son las del [post sobre el CFDI 4.0 en el consultorio](/es-mx/blog/cfdi-consultorio-dental/). La clave genérica es solo para quien no está en el padrón.

![Lista de facturas con sus estados: emitida, pagada, pagada en parte, vencida y borrador](/screenshots/invoices.png)

*Un listado de facturas emitidas, con el estado de cobro de cada una.*

## Los campos del comprobante que cambian

Estos son los campos del nodo Receptor que se llenan distinto, según la propia Guía de llenado del Anexo 20.

| Campo | Paciente inscrito en el RFC | Residente en el extranjero sin RFC |
|---|---|---|
| Rfc | Su RFC, que debe estar en la lista l_RFC de inscritos no cancelados | XEXX010101000, que la guía exceptúa de esa validación |
| Nombre | Como está registrado en el RFC | Como lo documenta el paciente |
| RegimenFiscalReceptor | El que tenga en el padrón | 616, Sin obligaciones fiscales |
| UsoCFDI | ✓ D01 si su régimen lo admite | ✗ S01, sin efectos fiscales |
| DomicilioFiscalReceptor | El código postal de su domicilio fiscal, asociado a su RFC | La guía exige esa asociación solo cuando el RFC no es genérico |
| ResidenciaFiscal | No aplica | La clave del país del catálogo c_Pais |
| NumRegIdTrib | No aplica | ~ Opcional en una consulta dental, ver abajo |

Sobre los dos últimos campos conviene ser preciso, porque circula la idea de que el identificador fiscal extranjero es obligatorio y en una consulta dental no lo es.

- **NumRegIdTrib** se captura, dice la guía, "cuando este sea residente en el extranjero", y es obligatorio únicamente "cuando se incluya el complemento de comercio exterior". Un tratamiento dental no lleva ese complemento. La propia guía añade que "si no existe el campo ResidenciaFiscal, este campo puede no existir".
- **ResidenciaFiscal** se vuelve obligatorio cuando el RFC del receptor es el genérico extranjero y, además, se incluye el complemento de comercio exterior o se registra el NumRegIdTrib. Es decir: los dos campos van juntos o no va ninguno.
- **El formato del identificador sí está validado**, y no para todos los países. El catálogo c_Pais trae una columna "Formato de Registro de Identidad Tributaria" y para Estados Unidos y Canadá exige nueve dígitos (`[0-9]{9}`). Para España, Alemania o Reino Unido esa columna viene vacía, así que el catálogo no fija formato.

## No hay IVA que devolver, porque no hay IVA que trasladar

Esta pregunta llega sola en cuanto el paciente ve la palabra factura, y se cierra en dos pasos.

El artículo 15, fracción XIV de la Ley del IVA exenta "los servicios profesionales de medicina, cuando su prestación requiera título de médico conforme a las leyes, siempre que sean prestados por personas físicas", y el artículo 41 del Reglamento de esa ley precisa que esos servicios "son los de médico, médico veterinario o cirujano dentista". No se traslada IVA, así que no hay nada que pedir de vuelta.

Y el esquema de devolución a turistas que a veces se cita no alcanza a una consulta. El artículo 31 de la Ley del IVA devuelve el impuesto a los extranjeros con calidad de turistas que salen por vía aérea o marítima, pero solo el que les fue trasladado "en la adquisición de mercancías", y además exige que la mercancía salga efectivamente del país y se verifique en la aduana. Un tratamiento no es una mercancía y no sale por la aduana.

## El expediente no cambia porque el paciente sea extranjero

Esta es la parte que menos cambia. La NOM-004-SSA3-2012 obliga a integrar y conservar el expediente a los prestadores de servicios de atención médica "de carácter público, social y privado" (apartado 5.1), sin distinguir de dónde es el paciente.

Los datos generales que pide el apartado 5.2 son el tipo, nombre y domicilio del establecimiento, en su caso la razón social del propietario, y "nombre, sexo, edad y domicilio del paciente". Nada más sobre su identificación.

- **La norma no menciona la CURP ni el RFC**, en ningún apartado. Un paciente que no tiene ninguno de los dos no es un problema para el expediente.
- **El domicilio que pide es el del paciente**, no un domicilio mexicano. El de su país cumple el apartado.
- **La historia clínica se adapta al odontólogo por la propia norma.** El apartado 6.1.2 pide la exploración física "o específicamente la información que corresponda a la materia del odontólogo", que es la puerta por la que entran el odontograma y el resto del registro dental.

El plazo de conservación tampoco cambia: cinco años contados desde la fecha del último acto médico, en los términos del apartado 5.4, que es lo que ya explica el [post sobre el expediente clínico y la NOM-004](/es-mx/blog/expediente-clinico-dental-nom-004/).

## El consentimiento informado y el idioma que la norma no regula

El apartado 10.1.1 de la NOM-004 lista lo que una carta de consentimiento informado debe contener como mínimo: nombre de la institución y del establecimiento, título del documento, lugar y fecha, acto autorizado, señalamiento de riesgos y beneficios esperados, autorización para atender contingencias y urgencias, nombre completo y firma del paciente, nombre completo y firma del médico que informa y recaba el consentimiento, y nombre completo y firma de dos testigos.

Leído entero, ese apartado no dice en qué idioma. Tampoco lo dice ninguna otra parte de la norma. Y el apartado 10.1.3 añade que se pueden recabar cartas adicionales a las obligatorias "sin que, para ello sea obligatorio el empleo de formatos impresos".

Lo que sí existe es un derecho lingüístico expreso, y no es el del paciente extranjero. El artículo 51 Bis 1 de la Ley General de Salud da a todos los usuarios el derecho a "recibir información suficiente, clara, oportuna, y veraz, así como la orientación que sea necesaria respecto de su salud y sobre los riesgos y alternativas de los procedimientos". Su segundo párrafo agrega que los usuarios originarios de pueblos y comunidades indígenas y afromexicanas "tendrán derecho a obtener información necesaria en su lengua". No hay un párrafo equivalente para quien habla otro idioma.

> **La norma fija el contenido, no el idioma.** De ahí que la pregunta de si vale un consentimiento firmado en inglés no se resuelva en la NOM-004, que no la contesta, sino en si la información fue "suficiente, clara, oportuna, y veraz" para ese paciente concreto, que es el deber que sí está escrito. Quien decide cómo documentar eso en tu consultorio es tu asesor, no este post.

![Dos personas intercambiando documentos sobre un mostrador de recepción](/photos/documentos-entrega-secretaria.jpg)
<!-- Fuente: https://www.pexels.com/photo/handing-out-of-documents-7821684/ · Licencia Pexels (uso comercial libre, sin atribución exigida), procedencia conforme registrada en los posts que ya usan este archivo. -->

*Entrega de documentación en el mostrador de recepción.*

## Lo que se lleva el paciente cuando el siguiente control es en otro país

Este es el caso que la norma sí resuelve con nombre propio, y el documento se llama resumen clínico. El apartado 4.10 lo define como el documento "en el cual, se registran los aspectos relevantes de la atención médica de un paciente, contenidos en el expediente clínico", y le fija un contenido mínimo.

1. **Que lo pida por escrito.** El apartado 5.6 es explícito: "Cuando se requiera un resumen clínico u otras constancias del expediente clínico, deberá ser solicitado por escrito". Esa solicitud es la que te deja constancia de qué entregaste y cuándo.
2. **Que lleve los seis elementos del apartado 4.10**: padecimiento actual, diagnósticos, tratamientos, evolución, pronóstico y estudios de laboratorio y gabinete. En una boca, eso significa el estado por diente y las radiografías, no un párrafo de cortesía.
3. **Si lo envías a un colega concreto, usa la nota de referencia o traslado.** El apartado 6.4 pide anexar copia del resumen clínico y consignar el establecimiento que envía, el establecimiento receptor y, dentro del resumen, el motivo de envío, la impresión diagnóstica y la terapéutica empleada si la hubo. Cuando no hay establecimiento receptor identificado, lo que procede es el resumen clínico a secas del punto anterior.
4. **Entrega copias y conserva el expediente.** El apartado 5.4 dice que los expedientes "son propiedad de la institución o del prestador de servicios médicos que los genera", y reconoce a la vez que el paciente "tiene derechos de titularidad sobre la información para la protección de su salud". Se va con su información, no con tu expediente.

> **El resumen clínico no es un favor ni un trámite de salida.** Es el único documento que la norma define para que la atención siga en otro lado, y es el que evita que el dentista del otro país reconstruya a ciegas lo que tú hiciste. Si el paciente viaja en tres días, escribirlo el mismo día de la última cita cuesta menos que buscarlo después.

Dos cosas quedan fuera de este post a propósito. No trata de cómo atraer pacientes de otro país ni de cuánto se ahorran viniendo, que es otro tema y no una cuestión de norma. Y la parte de protección de datos sigue siendo la de siempre, en el [aviso de privacidad del consultorio](/es-mx/blog/aviso-privacidad-consultorio-dental/) y en lo que pides a [tu proveedor de software](/es-mx/blog/proveedor-software-datos-personales-consultorio-dental/).

## Qué tiene que poder hacer tu software con este caso

Un paciente extranjero es, casi siempre, un expediente que se consulta cuando la persona ya no está enfrente. Vuelve una duda a los ocho meses, un colega pide el detalle de lo que se hizo, o el propio paciente escribe desde otro huso horario pidiendo el resumen otra vez. Lo que necesitas no es un módulo especial, es que el expediente completo, con sus radiografías y su consentimiento firmado, siga siendo recuperable años después sin depender de quién lo capturó.

Eso es lo que hace Dentalpin con el expediente: cada nota, radiografía y consentimiento queda con autoría y fecha en tu propio servidor, y se puede exportar sin pedir permiso a nadie. Es código abierto y gratis, y la [página de precios](/es-mx/precios/) es corta. Lo que no hace hoy: no emite CFDI ni timbra ante el SAT, así que la factura con el RFC genérico de este post sigue saliendo de tu sistema de facturación.

## Fuentes

Todo lo de abajo se consultó el 29 de diciembre de 2026.

- [Resolución Miscelánea Fiscal para 2026](https://dof.gob.mx/2025/SHCP/SHCP_281225_01.pdf), publicada en el DOF el 28 de diciembre de 2025, regla 2.7.1.23 (clave en el RFC genérica en CFDI y con residentes en el extranjero) y regla 2.7.1.26 (comprobantes de donativos).
- [Guía de llenado de los comprobantes fiscales digitales por Internet, Anexo 20](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/Anexo_20_Guia_de_llenado_CFDI.pdf), SAT, campos Rfc, DomicilioFiscalReceptor, ResidenciaFiscal, NumRegIdTrib, RegimenFiscalReceptor y UsoCFDI del nodo Receptor.
- [Catálogos del CFDI versión 4.0](http://omawww.sat.gob.mx/tramitesyservicios/Paginas/documentos/catCFDI_V_4_23032023.xls), SAT, hojas c_UsoCFDI, c_RegimenFiscal y c_Pais (catálogo versión 1, revisión 0, vigente desde el 1 de enero de 2022), enlazados desde la página del Anexo 20 del propio SAT.
- [Ley del Impuesto al Valor Agregado](https://www.diputados.gob.mx/LeyesBiblio/pdf/LIVA.pdf), artículos 15, fracción XIV y 31, Cámara de Diputados.
- [Reglamento de la Ley del Impuesto al Valor Agregado](https://www.diputados.gob.mx/LeyesBiblio/regley/Reg_LIVA_250914.pdf), artículo 41.
- [NOM-004-SSA3-2012, Del expediente clínico](https://sidof.segob.gob.mx/notas/docFuente/5272787), publicada en el DOF el 15 de octubre de 2012, apartados 4.10, 5.1, 5.2, 5.4, 5.6, 6.1.2, 6.4 y 10.1.
- [Ley General de Salud](https://www.diputados.gob.mx/LeyesBiblio/pdf/LGS.pdf), artículo 51 Bis 1, últimas reformas DOF 15-01-2026, Cámara de Diputados.

Esto no es asesoramiento legal ni fiscal. Las claves, las reglas y los plazos cambian, y la lectura que aplica a tu consultorio es la de tu contador y la de tu asesor.
