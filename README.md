# Canasta

App web para organizaciones comunitarias que entregan canastas familiares. Lleva quién debe, quién pagó, quién retiró, la caja y los totales, y reemplaza las planillas con que se hacía antes.

**Está en uso** en organizaciones comunitarias: https://canasta-p6cw.onrender.com

El código es privado porque es un trabajo independiente que usan organizaciones reales. Si quieres verlo para un proceso de selección, escríbeme por [LinkedIn](https://www.linkedin.com/in/gabriel-eduardo-gonz%C3%A1lez-soto-a22293293/).

## Qué hace

- **Familias:** ficha, cuota, deudas y pagos por año. Bajas, reactivación y lista de espera.
- **Entregas:** al crear una se revisa a quién se le cobra. La lista del día sirve para marcar retiros, cobrar e imprimir.
- **Pagos:** efectivo, transferencia o especie. Un pago cubre primero lo marcado y después lo más antiguo, y lo que sobra queda a favor. Avisa si un pago parece repetido.
- **WhatsApp:** comprobantes, estados de cuenta y recordatorios. La app deja el mensaje escrito y la persona lo envía.
- **Caja:** cuánto debería haber en efectivo y en la cuenta, con gastos, depósitos y otros ingresos.
- **Resumen:** totales por entrega y por familia, informes por mes o año y descargas para Excel.
- **Administración:** equipo y roles, configuración, historial de cambios y respaldo completo.

Los pagos y movimientos de caja nunca se borran: se anulan dejando el motivo.

## Roles

| Rol | Qué puede hacer |
|---|---|
| Solo lectura | Ver, con los datos personales a medias |
| Entregas y pagos | Marcar retiros, registrar y anular pagos, lista de espera |
| Tesorería | Lo anterior, más datos personales completos y la caja |
| Administración | Todo |

## Cómo está hecha

| Parte | Tecnología |
|---|---|
| Servidor | Node.js 22, Express, API REST |
| Base de datos | PostgreSQL en Neon, con migraciones SQL |
| App | Ionic + Angular (TypeScript), instalable en el celular |
| Ingreso | Cuentas de Google |
| Publicación | Render. Cada push a main corre las pruebas en GitHub Actions y solo publica si pasan |

Algunas decisiones:

- **Varias organizaciones en la misma base, cada una con sus datos separados.** La app se conecta con un usuario de PostgreSQL sin privilegios de superusuario, para que la separación no se pueda saltar. En producción no arranca si el usuario es superusuario.
- **Historial de cambios:** queda quién hizo cada cosa y cuándo.
- **Respaldo y restauración:** el respaldo baja en JSON; la restauración solo carga en una base vacía y comprueba que todo coincida.
- **Importación** del historial desde las planillas antiguas.

## Autor

Gabriel González Soto · [GitHub](https://github.com/Gegs-12358) · [LinkedIn](https://www.linkedin.com/in/gabriel-eduardo-gonz%C3%A1lez-soto-a22293293/)

Todos los derechos reservados.
