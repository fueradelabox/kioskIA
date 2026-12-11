# CLAUDE.md — kioskIA

Aplicación web de kiosco escolar con cuatro perfiles (estudiante, apoderado, vendedor y administrador): saldo, compras, metas de ahorro y límites de consumo. Descripción inferida del código; el `README` es el de la plantilla de Vite. Decide Felipe Vicencio.

## Comandos

Todo se corre dentro de `kioskia-app/`; la raíz no tiene `package.json`.

```bash
npm ci            # también en cada worktree nuevo
npm run lint      # eslint .
# typecheck: no hay script (por confirmar si se usa `npx tsc -b`)
# tests: no hay
npm run build     # vite build; no corre el typecheck
npm run dev       # servidor local de Vite
```

No hay CI: el repo no tiene `.github/workflows/`. Antes de dar algo por terminado, estos comandos terminan sin errores y su salida va en el PR.

## Trampas y decisiones

- El backend es Convex (`kioskia-app/convex/`). Cómo se levanta y se despliega el backend no está escrito en el repo (no hay script para ello): por confirmar.
- `convex/_generated/` está versionado aunque los `.gitignore` de la raíz lo listan. No lo edites a mano; lo genera Convex.
- `convex/seed.ts`, `convex/reset.ts` y `convex/debug.ts` son utilidades de desarrollo. No se ejecutan contra un deployment con datos reales.
- Los archivos `.env*` de `kioskia-app/` no se editan sin pedirlo; no copies sus valores a otros archivos ni agregues secretos ahí. Qué deployment es producción: por confirmar.
- `lint_results.txt` y `admin_lint_results.txt` son salidas guardadas de una corrida anterior (el primero termina con 23 errores): el lint no parte limpio. Córrelo y compara antes de atribuir un error a tu cambio.
- `schema_wallet.patch` es un parche suelto (saldo general en vez de saldo único). Si ya está aplicado: por confirmar.
- La raíz tiene un archivo duplicado `.gitignore 2`. No lo uses.
- `kioskia_stitch/` y `ui-kit-hub/` son maquetas HTML y capturas de referencia, no código de la aplicación.
- `.agent/skills/` trae guías escritas para otra herramienta de agentes; son referencia, no reglas de este archivo.
- Versión de Node: no está fijada (no hay `.nvmrc` ni `engines`): por confirmar.
- Despliegue del frontend: hay `kioskia-app/vercel.json` (reescritura de SPA); proyecto y disparador: por confirmar.

## Fuente de verdad

No hay specs ni decisiones de arquitectura en el repo: por confirmar dónde viven. Las maquetas de `kioskia_stitch/` y `ui-kit-hub/` son la única referencia de diseño versionada.

## Alcance y autonomía en este repo

- Sin preguntar: leer, editar, ramas (prefijos: por confirmar), commits, push de la rama de trabajo, PR en borrador, verificaciones.
- Requiere aprobación de Felipe Vicencio: fusionar a `main`, despliegues (frontend y Convex), cambios de esquema en `convex/schema.ts` que tocan datos existentes, secretos y proveedores externos.
- Nunca: push a `main`, force-push, `--admin`, saltar checks o hooks, ejecutar las funciones de `seed`, `reset` o `debug` contra producción.

## Qué se impone solo (y qué no)

- CI: no hay.
- Protección de la rama principal: por confirmar.
- Permisos del repo (`.claude/settings.json`): no hay.
- Hooks locales: ninguno versionado.
- Solo texto (depende del agente): alcance, verificar antes de usar, nivel de terminado y cierre.

## Reglas comunes

Copia de las reglas generales (`~/.claude/CLAUDE.md` en los Mac de Felipe), porque las sesiones en la nube solo leen este archivo. Lo específico de este repo, arriba, manda sobre esta sección.

- Al empezar: `git fetch` y una rama creada desde la rama principal actualizada. Repite el pedido en una línea: qué harás y qué no, y con qué motivo si harás algo distinto.
- Alcance: haz exactamente lo pedido; lo no pedido se propone en una línea al cierre. Una sesión, un frente, una rama. Una decisión de producto abierta se pregunta una vez, con tu opción recomendada, antes de escribir código.
- Verificar antes de usar: toda función, ruta, columna, variable de entorno, flag o recurso se abre en su fuente antes de usarlo; lo que no abriste no lo escribas. «No lo encontré» no es «no existe»: busca por tres vías y di dónde. Ningún recurso se da por existente en otro entorno. Comentarios y documentación describen lo que el código hace hoy. Las cifras salen de un comando que muestras; lo estimado se dice.
- Antes de codificar: un cambio no trivial lleva plan con criterios de aceptación comprobables; la lógica crítica, test primero con rojo mostrado y referencia independiente de la implementación. Si el plan no sirve, detente y dilo.
- Autonomía: sin preguntar, leer, editar, ramas, commits, push de tu rama, PR en borrador y poner la rama al día con un merge de la principal. Pregunta una vez, con tu opción recomendada, por contratos públicos, migraciones que tocan datos, dependencias nuevas y deuda deliberada. Nunca, salvo que este archivo lo autorice: push a la rama principal, force-push, `--admin`, `--no-verify` u otra forma de saltar checks, fusionar, desplegar a producción, aplicar infraestructura o escribir en bases de producción, leer o escribir secretos. Lo que `.claude/settings.json` bloquea no se intenta por otra vía (`git -C`, `sh -c`, la API de GitHub).
- Bloqueo: unos 4 intentos con enfoques distintos; después detente y escala con qué probaste y qué falló. No cierres un turno con una pregunta si puedes seguir con lo que no depende de la respuesta.
- Trabajo en paralelo: una sesión por worktree (`claude -w <nombre>`); en un checkout nuevo corre primero el comando de instalación.
- Terminado: declara el nivel con evidencia (código: los comandos de verificación de arriba corridos en el momento; main: fusionado con los checks en verde; staging, si existe; prod: criterio comprobado con un dato real). Antes de declarar código, pide una revisión independiente (`/code-review` o un subagente que no escribió el cambio), contrastada con la spec si existe. Sin placeholders, `TODO` ni `catch` que traguen errores; un test que no puede fallar no es evidencia.
- Comunicación: en español; evidencia antes que narrativa; lo inferido se marca como inferido; una violación de estas reglas se declara.
- Cierre: cada entrega termina con este bloque y nada después:

      ## Cierre
      - Pedido: <una línea>
      - Hecho: <qué quedó, con PR o commit>
      - Nivel: código | main | staging | prod verificado
      - Evidencia: <comando y resultado, o enlace>
      - Sin verificar: <lista, o «nada»>
      - Te toca: <una decisión con mi opción recomendada, o «nada»>
