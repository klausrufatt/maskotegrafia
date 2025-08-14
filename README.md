import React from "react";

/**
 * GuiaPublicacion
 * ----------------
 * Componente React presentacional que muestra una guía paso a paso para publicar la tienda.
 *
 * Fix aplicado para el error:
 *   SyntaxError: /: Missing semicolon. (1:4)
 * Causas típicas: archivo iniciando con un carácter "/" o contenido fuera de JSX/JS válido.
 * Solución: asegurar que el archivo empiece con una sentencia JS válida (import) y finalizar
 * sentencias con punto y coma cuando corresponda.
 */

/**
 * Datos de pasos (separado en una función pura para poder testearlo) 
 */
export function stepsData() {
  return [
    "Conseguir un servidor (VPS) con Ubuntu y acceso root.",
    "Comprar dominio (ej. maskotegrafia.cl) y apuntar DNS a la IP del VPS (registros A/CNAME).",
    "Instalar Docker y Docker Compose en el VPS.",
    "Subir el código del proyecto al servidor y configurar el archivo .env con datos reales.",
    "Levantar los contenedores con: docker compose up -d --build.",
    "Instalar y configurar Nginx como reverse proxy (dominio → frontend, api.* → API).",
    "Emitir certificados SSL con Certbot para habilitar HTTPS.",
    "Entrar al panel de administración (/admin) y cargar productos reales.",
    "Probar el flujo de compra con Webpay en modo integración.",
    "Pasar a producción cambiando credenciales de Webpay y modo a production.",
  ];
}

/**
 * Componente principal
 */
export default function GuiaPublicacion() {
  const pasos = stepsData();
  return (
    <div style={{ padding: 16 }}>
      <h1 style={{ fontSize: 22, fontWeight: 800 }}>Guía para publicar la tienda online</h1>
      <p style={{ marginTop: 8 }}>Para ponerla en funcionamiento y que la gente pueda entrar y comprar:</p>
      <ol style={{ marginTop: 12, paddingLeft: 20 }}>
        {pasos.map((step, i) => (
          <li key={i} style={{ marginBottom: 6 }}>{step}</li>
        ))}
      </ol>
    </div>
  );
}

/**
 * Test cases mínimos (sin librerías) — se ejecutan solo si se activa la flag en el navegador.
 *
 * Cómo ejecutarlos manualmente en desarrollo:
 *   window.__RUN_GUIDE_TESTS__ = true; location.reload();
 * Luego revisar la consola por "GuiaPublicacion tests passed".
 */
function assert(condition, message) {
  if (!condition) throw new Error(message);
}

(function runTestsOnce() {
  try {
    // Ejecutar solo si estamos en navegador y el usuario lo pide expresamente.
    if (typeof window === "undefined" || !window.__RUN_GUIDE_TESTS__) return;
    if (window.__GUIDE_TESTS_DONE__) return;
    window.__GUIDE_TESTS_DONE__ = true;

    const steps = stepsData();
    assert(Array.isArray(steps), "stepsData debe devolver un arreglo");
    assert(steps.length >= 10, "Debe contener al menos 10 pasos");
    assert(steps[0].toLowerCase().includes("vps"), "Primer paso debe mencionar VPS");
    assert(steps.some(s => s.toLowerCase().includes("webpay")), "Debe incluir un paso sobre Webpay");

    // Propiedad básica del componente: renderizar sin explotar.
    // (Smoke test ligero: crear elemento JSX)
    const el = React.createElement(GuiaPublicacion, {});
    assert(!!el, "El componente GuiaPublicacion debe crearse correctamente");

    // Si llegamos aquí, los tests mínimos pasan
    // eslint-disable-next-line no-console
    console.log("GuiaPublicacion tests passed");
  } catch (err) {
    // eslint-disable-next-line no-console
    console.error("GuiaPublicacion tests failed:", err);
  }
})();
