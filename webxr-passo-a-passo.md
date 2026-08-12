# Guia passo a passo — Criar o projeto WebXR (VR/AR)

TypeScript + Vite + Three.js + WebXR.

---

## 0. Pré-requisitos (instalar uma vez)

- **Node.js 18+** (recomendado 20+). Verifique:

  ```bash
  node -v
  npm -v
  ```

  Se não tiver, baixe em <https://nodejs.org> (versão LTS).

- **VSCode** instalado.

- Para testar de verdade: um **Meta Quest** (VR) ou um **Android com Chrome + ARCore** (AR). No desktop dá para simular com a extensão *Immersive Web Emulator*.

---

## 1. Criar o projeto base com Vite

Abra o terminal na pasta onde você guarda seus projetos e rode:

```bash
npm create vite@latest webxr-app -- --template vanilla-ts
cd webxr-app
```

> `vanilla-ts` = TypeScript puro, sem framework (React/Vue). É o ideal para Three.js.

Abra no VSCode:

```bash
code .
```

---

## 2. Instalar as dependências

```bash
# Biblioteca 3D + tipos do TypeScript
npm install three
npm install -D @types/three

# Plugin que gera HTTPS automático no dev server (WebXR EXIGE HTTPS)
npm install -D @vitejs/plugin-basic-ssl
```

---

## 3. Limpar o template

O template do Vite cria arquivos de exemplo que não vamos usar. Apague:

```bash
# Linux/macOS
rm -f src/counter.ts src/typescript.svg src/style.css public/vite.svg

# Windows (PowerShell)
del src\counter.ts, src\typescript.svg, src\style.css, public\vite.svg
```

---

## 4. Criar/editar os arquivos

Substitua o conteúdo dos arquivos abaixo (crie os que não existirem).

### 4.1. `index.html` (na raiz do projeto)

```html
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>WebXR + Three.js + TypeScript</title>
    <style>
      * { margin: 0; padding: 0; box-sizing: border-box; }
      html, body { height: 100%; overflow: hidden; background: #101015; }
      #app { position: fixed; inset: 0; }
      #info {
        position: fixed;
        top: 12px;
        left: 0;
        width: 100%;
        text-align: center;
        color: #fff;
        font-family: system-ui, sans-serif;
        font-size: 14px;
        pointer-events: none;
        text-shadow: 0 1px 3px rgba(0,0,0,0.6);
      }
    </style>
  </head>
  <body>
    <div id="app"></div>
    <div id="info">Clique em <b>ENTER VR</b> ou <b>START AR</b>. No desktop, arraste para orbitar.</div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

### 4.2. `vite.config.ts` (na raiz)

```ts
import { defineConfig } from 'vite';
import basicSsl from '@vitejs/plugin-basic-ssl';

// WebXR exige HTTPS (contexto seguro), inclusive na rede local.
// O basicSsl gera um certificado autoassinado automaticamente.
export default defineConfig({
  plugins: [basicSsl()],
  server: {
    host: true, // escuta em 0.0.0.0 -> acessível pelos outros aparelhos da rede
    port: 5173,
    // Se for usar um túnel (cloudflared/ngrok), libere o host aqui:
    // allowedHosts: ['.trycloudflare.com', '.ngrok-free.app'],
  },
  build: {
    target: 'es2020',
    sourcemap: true,
  },
});
```

### 4.3. `tsconfig.json` (na raiz — substitua o gerado)

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "module": "ESNext",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,

    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,

    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,

    "types": ["vite/client"]
  },
  "include": ["src", "vite.config.ts"]
}
```

### 4.4. `src/vite-env.d.ts`

```ts
/// <reference types="vite/client" />
```

### 4.5. `src/scene.ts`

```ts
import * as THREE from 'three';

/**
 * Encapsula a cena, a câmera e os objetos de exemplo.
 * `interactive` é a lista de objetos que os controllers podem apontar/pegar.
 */
export class XRScene {
  readonly scene = new THREE.Scene();
  readonly camera: THREE.PerspectiveCamera;
  readonly interactive: THREE.Object3D[] = [];

  private cubes: THREE.Mesh[] = [];

  constructor() {
    this.scene.background = new THREE.Color(0x101015);

    this.camera = new THREE.PerspectiveCamera(
      70,
      window.innerWidth / window.innerHeight,
      0.01,
      100,
    );
    this.camera.position.set(0, 1.6, 3); // altura dos olhos (metros)

    this.addLights();
    this.addFloor();
    this.addSampleObjects();
  }

  private addLights(): void {
    const hemi = new THREE.HemisphereLight(0xffffff, 0x444455, 1.0);
    hemi.position.set(0, 1, 0);
    this.scene.add(hemi);

    const dir = new THREE.DirectionalLight(0xffffff, 1.5);
    dir.position.set(1, 3, 2);
    this.scene.add(dir);
  }

  private addFloor(): void {
    const grid = new THREE.GridHelper(10, 20, 0x4f7cff, 0x2a2a35);
    this.scene.add(grid);
  }

  private addSampleObjects(): void {
    const geometry = new THREE.BoxGeometry(0.25, 0.25, 0.25);
    const colors = [0x4f7cff, 0x22c55e, 0xf97316, 0xef4444, 0xa855f7];

    for (let i = 0; i < 5; i++) {
      const material = new THREE.MeshStandardMaterial({
        color: colors[i],
        roughness: 0.4,
        metalness: 0.1,
      });
      const cube = new THREE.Mesh(geometry, material);
      cube.position.set(-1 + i * 0.5, 1.2, -1);
      cube.userData.baseY = cube.position.y;
      this.scene.add(cube);
      this.cubes.push(cube);
      this.interactive.push(cube);
    }
  }

  /** Animação simples: cubos flutuando e girando. */
  update(delta: number): void {
    const t = performance.now() / 1000;
    this.cubes.forEach((cube, i) => {
      cube.rotation.x += delta * 0.5;
      cube.rotation.y += delta * 0.8;
      cube.position.y = cube.userData.baseY + Math.sin(t * 2 + i) * 0.08;
    });
  }
}
```

### 4.6. `src/controllers.ts`

```ts
import * as THREE from 'three';
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';

/**
 * Configura os dois controllers XR:
 *  - modelo 3D do controle
 *  - um "raio" de apontamento
 *  - pegar/soltar objetos com o gatilho (selectstart/selectend)
 */
export function setupControllers(
  renderer: THREE.WebGLRenderer,
  scene: THREE.Scene,
  interactive: THREE.Object3D[],
) {
  const raycaster = new THREE.Raycaster();
  const tempMatrix = new THREE.Matrix4();
  const modelFactory = new XRControllerModelFactory();

  const rayGeometry = new THREE.BufferGeometry().setFromPoints([
    new THREE.Vector3(0, 0, 0),
    new THREE.Vector3(0, 0, -1),
  ]);
  const rayLine = new THREE.Line(
    rayGeometry,
    new THREE.LineBasicMaterial({ color: 0xffffff }),
  );
  rayLine.scale.z = 5;

  const controllers: THREE.XRTargetRaySpace[] = [];
  const selected = new Map<THREE.XRTargetRaySpace, THREE.Object3D>();

  for (let i = 0; i < 2; i++) {
    const controller = renderer.xr.getController(i);
    controller.add(rayLine.clone());
    scene.add(controller);

    controller.addEventListener('selectstart', () => onSelectStart(controller));
    controller.addEventListener('selectend', () => onSelectEnd(controller));
    controllers.push(controller);

    const grip = renderer.xr.getControllerGrip(i);
    grip.add(modelFactory.createControllerModel(grip));
    scene.add(grip);
  }

  function intersect(controller: THREE.XRTargetRaySpace): THREE.Intersection | null {
    tempMatrix.identity().extractRotation(controller.matrixWorld);
    raycaster.ray.origin.setFromMatrixPosition(controller.matrixWorld);
    raycaster.ray.direction.set(0, 0, -1).applyMatrix4(tempMatrix);
    const hits = raycaster.intersectObjects(interactive, false);
    return hits.length > 0 ? hits[0] : null;
  }

  function onSelectStart(controller: THREE.XRTargetRaySpace): void {
    const hit = intersect(controller);
    if (hit) {
      const obj = hit.object;
      controller.attach(obj); // "gruda" o objeto na mão
      selected.set(controller, obj);
    }
  }

  function onSelectEnd(controller: THREE.XRTargetRaySpace): void {
    const obj = selected.get(controller);
    if (obj) {
      scene.attach(obj); // solta de volta na cena
      selected.delete(controller);
    }
  }

  return {
    /** Realça o objeto sob a mira de cada controller. */
    update(): void {
      for (const material of highlightReset) material.emissive.setHex(0x000000);
      highlightReset.length = 0;

      for (const controller of controllers) {
        if (selected.has(controller)) continue;
        const hit = intersect(controller);
        const mesh = hit?.object as THREE.Mesh | undefined;
        const mat = mesh?.material as THREE.MeshStandardMaterial | undefined;
        if (mat && 'emissive' in mat) {
          mat.emissive.setHex(0x333333);
          highlightReset.push(mat);
        }
      }
    },
  };
}

const highlightReset: THREE.MeshStandardMaterial[] = [];
```

### 4.7. `src/ar.ts`

```ts
import * as THREE from 'three';

/**
 * Hit-test de AR: detecta superfícies reais e mostra um retículo onde você
 * aponta. Ao tocar a tela, planta um objeto naquele ponto do mundo real.
 * Só funciona dentro de uma sessão AR com a feature 'hit-test'.
 */
export function setupARHitTest(
  renderer: THREE.WebGLRenderer,
  scene: THREE.Scene,
) {
  const reticle = new THREE.Mesh(
    new THREE.RingGeometry(0.07, 0.09, 32).rotateX(-Math.PI / 2),
    new THREE.MeshBasicMaterial({ color: 0x4f7cff }),
  );
  reticle.matrixAutoUpdate = false;
  reticle.visible = false;
  scene.add(reticle);

  let hitTestSource: XRHitTestSource | null = null;
  let requested = false;

  const controller = renderer.xr.getController(0);
  controller.addEventListener('select', () => {
    if (!reticle.visible) return;
    const mesh = new THREE.Mesh(
      new THREE.CylinderGeometry(0.05, 0.05, 0.2, 24),
      new THREE.MeshStandardMaterial({ color: 0x22c55e, roughness: 0.5 }),
    );
    mesh.position.setFromMatrixPosition(reticle.matrix);
    mesh.position.y += 0.1;
    scene.add(mesh);
  });
  scene.add(controller);

  return {
    update(frame: XRFrame): void {
      const session = renderer.xr.getSession();
      if (!session) return;

      const referenceSpace = renderer.xr.getReferenceSpace();
      if (!referenceSpace) return;

      if (!requested) {
        requested = true;
        session.requestReferenceSpace('viewer').then((viewerSpace) => {
          session.requestHitTestSource?.({ space: viewerSpace })?.then((source) => {
            hitTestSource = source;
          });
        });
        session.addEventListener('end', () => {
          requested = false;
          hitTestSource = null;
        });
      }

      if (!hitTestSource) return;

      const results = frame.getHitTestResults(hitTestSource);
      if (results.length > 0) {
        const pose = results[0].getPose(referenceSpace);
        if (pose) {
          reticle.visible = true;
          reticle.matrix.fromArray(pose.transform.matrix);
        }
      } else {
        reticle.visible = false;
      }
    },
  };
}
```

### 4.8. `src/main.ts` (ponto de entrada — substitui o gerado)

```ts
import * as THREE from 'three';
import { VRButton } from 'three/addons/webxr/VRButton.js';
import { ARButton } from 'three/addons/webxr/ARButton.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { XRScene } from './scene';
import { setupControllers } from './controllers';
import { setupARHitTest } from './ar';

// --- Renderer ---
const container = document.getElementById('app') as HTMLDivElement;

const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.xr.enabled = true; // habilita o loop WebXR
container.appendChild(renderer.domElement);

// --- Cena ---
const xr = new XRScene();

// Órbita com o mouse no desktop (fora do modo imersivo)
const orbit = new OrbitControls(xr.camera, renderer.domElement);
orbit.target.set(0, 1.2, -1);
orbit.update();

// --- Controllers XR ---
const controllers = setupControllers(renderer, xr.scene, xr.interactive);

// --- AR hit-test ---
const arHitTest = setupARHitTest(renderer, xr.scene);

// --- Botões VR e AR ---
document.body.appendChild(VRButton.createButton(renderer));
document.body.appendChild(
  ARButton.createButton(renderer, {
    requiredFeatures: ['hit-test'],
    optionalFeatures: ['local-floor', 'bounded-floor', 'dom-overlay'],
    domOverlay: { root: document.body },
  }),
);

// --- Loop de animação (use setAnimationLoop, NÃO requestAnimationFrame) ---
const clock = new THREE.Clock();

renderer.setAnimationLoop((_timestamp, frame) => {
  const delta = clock.getDelta();
  xr.update(delta);
  controllers.update();
  if (frame) arHitTest.update(frame);
  renderer.render(xr.scene, xr.camera);
});

// --- Responsividade ---
window.addEventListener('resize', () => {
  xr.camera.aspect = window.innerWidth / window.innerHeight;
  xr.camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```

### 4.9. `package.json` — ajuste os scripts

Deixe a seção `scripts` assim:

```json
"scripts": {
  "dev": "vite --host",
  "build": "tsc --noEmit && vite build",
  "preview": "vite preview --host",
  "typecheck": "tsc --noEmit"
}
```

---

## 5. Rodar o projeto

```bash
npm run dev
```

O terminal mostra dois endereços, por exemplo:

```text
➜  Local:   https://localhost:5173/
➜  Network: https://192.168.x.x:5173/
```

- **No PC (desenvolver):** abra o endereço **Local**. Na primeira vez o navegador avisa do certificado autoassinado — clique em **Avançado → Continuar**. É normal: WebXR só roda em HTTPS.
- Para simular VR no desktop, instale a extensão **Immersive Web Emulator** (Chrome), abra o DevTools → aba **WebXR**, escolha um dispositivo e recarregue.

Verificar se compila sem erros de tipo:

```bash
npm run typecheck
npm run build
```

---

## 6. Testar no celular / headset (rede local)

O celular precisa acessar o IP do PC na porta 5173. **Atenção ao IP correto:**

- Confirme que o servidor está escutando em todas as interfaces: `netstat -ano | findstr :5173` deve mostrar `0.0.0.0:5173 ... LISTENING`.

No Android, use **Chrome** (o Safari do iPhone não tem WebXR). Aceite o aviso de certificado.

---

## 7. Alternativa infalível: túnel (recomendado p/ celular)

Se o acesso por IP local der trabalho (firewall, isolamento de rede, ou o Android recusar o certificado autoassinado), use um túnel. Ele te dá uma URL pública com **HTTPS confiável** — ideal para WebXR — funcionando de qualquer rede:

```bash
# instale o cloudflared uma vez (https://developers.cloudflare.com/cloudflared/)
# depois, com o "npm run dev" rodando em outro terminal:
cloudflared tunnel --url http://localhost:5173
```

Copie a URL `https://xxxx.trycloudflare.com` que ele imprime e abra no celular.

**Importante:** libere o host do túnel no `vite.config.ts`, senão o Vite recusa a conexão. Descomente/edite:

```ts
server: {
  host: true,
  port: 5173,
  allowedHosts: ['.trycloudflare.com'],
}
```

---

## 8. Estrutura final

```text
webxr-app/
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── src/
    ├── main.ts          # renderer, botões VR/AR, loop
    ├── scene.ts         # cena, câmera, luzes, objetos
    ├── controllers.ts   # controles de VR
    ├── ar.ts            # hit-test de AR
    └── vite-env.d.ts
```

---

## 9. Comandos — resumo rápido

```bash
# criar
npm create vite@latest webxr-app -- --template vanilla-ts
cd webxr-app

# dependências
npm install three
npm install -D @types/three @vitejs/plugin-basic-ssl

# (edite os arquivos conforme a seção 4)

# rodar
npm run dev

# validar
npm run typecheck
npm run build

# túnel para o celular (opcional, em outro terminal)
cloudflared tunnel --url http://localhost:5173
```

---

## 10. Próximos passos

- Carregar modelos 3D `.glb`/`.gltf` com `GLTFLoader` (`three/addons/loaders/GLTFLoader.js`).
- Física com `cannon-es` ou `@dimforge/rapier3d`.
- Interface dentro do VR com `three-mesh-ui`.
- Áudio espacial com `THREE.PositionalAudio`.

### Referências

- WebXR Device API — <https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API>
- Three.js WebXR — <https://threejs.org/docs/#manual/en/introduction/How-to-create-VR-content>
- Exemplos WebXR do Three.js — <https://threejs.org/examples/?q=webxr>
- Compatibilidade — <https://immersiveweb.dev/>
