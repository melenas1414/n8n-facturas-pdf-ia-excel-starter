# n8n — Automatización de Facturas PDF con IA hacia Excel / Google Sheets

Plantilla gratuita en **n8n** para extraer automáticamente proveedor, fecha, número de factura, base imponible, IVA y total desde facturas en PDF/texto usando **Claude AI** y volcarlas en formato estructurado listo para Excel o Google Sheets.

> Mantenido por [OnlineExpansions](https://onlineexpansions.com/) — Especialistas en [Automatización de Procesos Empresariales](https://onlineexpansions.com/automatizacion-de-procesos-empresariales/) y [Facturación y flujos ERP/CRM con n8n](https://onlineexpansions.com/automatizar-facturacion-erp-crm-con-n8n-ia-espana/).

---

## Cómo funciona `workflow.json`

1. **Webhook de entrada:** Recibe el texto extraído de una factura (desde correo IMAP, carpeta Drive o escáner OCR).
2. **Extracción estructurada en JSON con Claude API:** Devuelve estrictamente `{ proveedor, cif, numero_factura, fecha, base_imponible, iva, total, moneda }` sin texto libre adicional.
3. **Validación de campos y salida limpia:** Lista para conectar a Google Sheets, Excel 365, Holded o tu ERP interno.

## Variables de Entorno

```env
ANTHROPIC_API_KEY=sk-ant-tu-clave
```

> **Nota técnica:** Este flujo automatiza la captura administrativa de datos; la validación contable y fiscal definitiva corresponde siempre al departamento contable o asesoría de la empresa.

---

## Recursos Relacionados

- [Automatización de Procesos Empresariales con IA y n8n](https://onlineexpansions.com/automatizacion-de-procesos-empresariales/)
- [Automatizar Facturación ERP/CRM con n8n en España](https://onlineexpansions.com/automatizar-facturacion-erp-crm-con-n8n-ia-espana/)

## Licencia

GPLv3 — Autor: Santiago Galán ([onlineexpansions.com](https://onlineexpansions.com)).
