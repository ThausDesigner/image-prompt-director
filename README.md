# Image Prompt Director (Skill)

Skill interativa de engenharia de prompts visuais e direção fotográfica para geração de imagens com IA (**Google Flow**, **Nano Banana**, **Midjourney**, **ChatGPT Image**, **Flux** e **Upscale/Restauração 4K em JSON**).

## O que esta skill faz

- **Fluxo guiado por perguntas (`ask_question`):** antes de montar o prompt ou gerar a imagem, conduz uma entrevista rápida de direção visual (enquadramento, ângulo, composição, câmera/lente, iluminação, clima/tempo, color grading, figurino, ambiente e proporção).
- **Modo Google Flow (Attachment-Driven):** gera prompts sem traços físicos fixos, direcionando explicitamente o uso do personagem anexado na caixa de anexos do Flow — permitindo reutilizar o mesmo prompt com qualquer personagem sem conflitos.
- **Anti-Perfeição de IA & Espontaneidade Real:** elimina o "sorriso automático de IA" e o "espontâneo fingido", combinando **distância física real de observador + lentes teleobjetivas (`135mm` a `600mm`)**, reflexos de movimento no canto do quadro (*motion blur*) e micro-imperfeições humanas no ambiente.
- **Vocabulário Técnico Completo em `references/`:**
  - `references/camera-lighting-framing.md` — Ângulos, câmeras e lentes, movimentos de câmera, composições, iluminação, clima/tempo e color grading.
  - `references/subjects-scenes-styles.md` — Poses, ações, emoções, figurinos/estilos, ambientes/cenários, cultura, estilos de animação e tipos de fotografia.
  - `references/products-mockups-arch-food.md` — Produtos (decoração e materiais/texturas), mockups, arquitetura, fotografia de comida e JSON de restauração/upscale 4K.
  - `references/prompt-templates.md` — 45 templates prontos de fotografia, editorial, logos 3D, ícones e campanhas.

## Estrutura

```text
image-prompt-director/
├── SKILL.md
├── README.md
└── references/
    ├── camera-lighting-framing.md
    ├── subjects-scenes-styles.md
    ├── products-mockups-arch-food.md
    └── prompt-templates.md
```

## Como instalar

### Antigravity (Global — disponível em todos os projetos)

**Windows (PowerShell):**
```powershell
git clone https://github.com/ThausDesigner/image-prompt-director.git "$env:USERPROFILE\.gemini\config\skills\image-prompt-director"
```

**macOS / Linux:**
```bash
git clone https://github.com/ThausDesigner/image-prompt-director.git ~/.gemini/config/skills/image-prompt-director
```

### Apenas em um projeto específico (Workspace)

```bash
git clone https://github.com/ThausDesigner/image-prompt-director.git .agents/skills/image-prompt-director
```

## Como usar

Depois de instalar, basta pedir no chat algo como:
- *"Vamos criar uma imagem usando a skill image-prompt-director"*
- *"Crie 5 prompts de ambientação para o Google Flow usando o personagem da caixa de anexos"*
- *"Gere um prompt de fotografia de produto com luz lateral e lente macro"*
