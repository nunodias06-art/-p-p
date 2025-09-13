```
SiteMatraquilhos/
├─ package.json ← conteúdo do canvas
├─ vite.config.js ← configuração do Vite
├─ public/
│ ├─ matraquilhos.jpg ← imagem de exemplo
│ └─ pingpong.jpg ← imagem de exemplo
├─ src/
│ ├─ main.jsx ← código do canvas
│ ├─ Home.jsx ← código do canvas
│ └─ index.css ← código do canvas
└─ README.md ← instruções de setup
```


---


### vite.config.js
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'


export default defineConfig({
plugins: [react()],
})
```


---
### README.md
```
# Site Matraquilhos


## Instalação
1. Clona o repositório.
2. Instala Node.js se ainda não tiveres.
3. No terminal:
npm install
npm run dev


## Executar localmente
Abre http://localhost:5173


## Publicar
1. Cria conta no Vercel ou Netlify.
2. Liga ao GitHub.
3. Faz push do repositório.
4. Vercel/Netlify constrói automaticamente o site e fornece o link.
```


---


Com esta estrutura, basta fazer **push do repositório para GitHub** e ligar ao Vercel/Netlify. Todas as dependências e imagens de exemplo já estão no lugar.
