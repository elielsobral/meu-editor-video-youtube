# Meu Editor de Vídeo — Pipeline com IA para YouTube (PT-BR)

> **Fork nacionalizado para Português Brasileiro** do projeto open-source
> [YouTube AI Video Editing System](https://github.com/sirioberati/YouTube-AI-Video-Editing-System)
> de Sírio Berati, adaptado para gravação, transcrição e edição de conteúdo falado em português.

**Um fluxo open-source para gravar, cortar com assistência de IA, projetar vinhetas e motion graphics, animar e entregar o vídeo final ao editor.**

> **Personalize os quadros (boards) você mesmo.** Os boards inclusos são modelos base, não uma identidade visual final. Ajuste cores, fontes, formas e layouts para o seu canal.

O Eyeline conecta o roteiro que você lê, as tomadas que você grava, os clipes de origem que você corta e os visuais que você desenha. Todo o fluxo guarda suas decisões em Markdown e JSON legíveis — você pode usar o agente de IA que quiser, alterar as regras e continuar editando manualmente.

## O que está incluído

| Parte | O que faz |
| --- | --- |
| **Eyeline Teleprompter** | Lê um roteiro, acompanha sua voz (`pt-BR` por padrão), grava o áudio do microfone, marca erros (*flubs*), rastreia tentativas e sincroniza telas na rede local. |
| **Eyeline Edit** | Revisa clipes ligados à origem, inspeciona forma de onda e cronologia de palavras, ajusta limites de corte, religa gravações de câmera e exporta vídeo/áudio. |
| **Ferramentas de corte com IA** | Transcrevem as tomadas (Whisper em português), estimam sincronia e deriva da câmera, geram proxies de tomada completa, propõem um corte candidato e apontam possíveis erros de transcrição ou de borda. |
| **Instruções de agentes** | Separam responsabilidades de gravação, corte, revisão, design, animação e entrega ao editor. Use com um agente de código capaz de ler arquivos e executar comandos. |
| **Workflow de design** | 267 boards HTML de referência (246 animados), 8 modelos estáticos simples, 3 briefings de design preenchidos e prompts para planejar, construir e revisar boards. Use a ferramenta de design que preferir. |
| **Animação / motion graphics** | Biblioteca animada com play/pause/scrub, timelines em JSON e renderizador local de quadros alinhado à narração. |
| **Entrega ao editor** | Árvore de pastas previsível, áudio aprovado, mapeamento para a origem, boards renderizados, legendas e checklist de finalização para Resolve, Premiere ou outro editor. |
| **Skills (modelos)** | Templates propositalmente sem configuração, prontos para você moldar à sua voz, design, ritmo e movimento. |

> Esta é uma versão inicial, **não** um editor "one-click" sem supervisão. Decisões de corte precisam de revisão humana. O reconhecimento de fala pode transformar uma palavra mal pronunciada em uma transcrição corretamente escrita, e silêncio na forma de onda não prova que uma palavra terminou.

![Eyeline Edit — preview, transcrição e timeline ligada à origem](docs/media/editor-demo.gif)

## Pré-requisitos

- **Python 3.10+**
- **[uv](https://docs.astral.sh/uv/)** (gerenciador de ambientes/dependências)
- **FFmpeg** — necessário para cortes, proxies e renderização
  - Debian/Ubuntu: `sudo apt install ffmpeg`
  - macOS: `brew install ffmpeg`
  - Windows: baixe em [ffmpeg.org](https://ffmpeg.org/download.html) e adicione ao PATH
- **Chrome ou Edge** — recomendado (reconhecimento de voz do navegador)
- Nenhuma chave de API é necessária para iniciar os apps. Os modelos do Whisper e as dependências Python são baixados no primeiro uso.

## Início rápido

```bash
git clone https://github.com/elielsobral/meu-editor-video-youtube.git
cd meu-editor-video-youtube
```

### 1. Teleprompter

```bash
python3 apps/teleprompter/server.py
```

Abra `http://localhost:5317`. No Windows, use `py` no lugar de `python3`.

- Os projetos são salvos em `~/Eyeline/Projects` por padrão.
- Para usar outro diretório, defina `EYELINE_DATA` antes de iniciar.
- Para exibir o roteiro em um iPad/celular na mesma Wi-Fi, suba com `--lan` e abra o IP mostrado no terminal.

### 2. Editor

Em um segundo terminal:

```bash
uv run apps/eyeline-edit/edit_server.py
```

Abra `http://localhost:5320`. O editor precisa de um projeto Eyeline com plano de corte e proxies de tomada completa.

### 3. Teste sem gravar nada (demo)

```bash
uv run tools/create_demo.py
uv run apps/eyeline-edit/edit_server.py .local/demo/01-recording
```

A demo cria mídia sintética de câmera/áudio localmente; não contém gravações reais.

## Fluxo: gravar → cortar → design → animar → finalizar

```mermaid
flowchart LR
  A[Roteiro + Teleprompter] --> B[Tomadas + áudio + JSON]
  B --> C[Corte candidato por IA]
  C --> D[Eyeline Edit + revisão humana]
  D --> E[WAV aprovado + transcrição]
  E --> F[Design brief + boards HTML]
  F --> G[Animação + motion graphics]
  G --> H[Entrega ao editor + vídeo final]
```

1. **Grave no teleprompter.** A pasta da gravação guarda áudio do microfone, snapshots do roteiro, metadados da tomada, legendas e um relatório legível.
2. **Revise o corte assistido por IA.** Edite os intervalos de origem, mantenha *handles* completos e nunca substitua os clipes originais por um arquivo achatado. O assembler experimental escreve `plan.candidate.json` sem tocar no seu `plan.json` ativo.
3. **Projete os boards.** Trabalhe a partir do **transcrição do corte final aprovado**. Navegue pela biblioteca com:
   ```bash
   python3 -m http.server 5331 --directory templates/design
   ```
   e abra `http://localhost:5331/`. Personalize cores, fontes e dados antes da produção.
4. **Adicione animação.** Cada board expõe `window.seek(seconds)`, então preview e export compartilham o mesmo estado determinístico. Renderize a partir de uma [timeline JSON](examples/board-timeline.json).
5. **Entregue ao editor.** Passe o corte aprovado, o WAV e a transcrição, o plano ligado à origem, os assets de design, os boards renderizados e o manifesto de tempos. A montagem final acontece em Resolve, Premiere ou outro NLE.

## Nacionalização PT-BR (o que mudou neste fork)

Este fork adapta o pipeline para português brasileiro:

| Componente | Alteração |
| --- | --- |
| Teleprompter | Idioma padrão `pt-BR` no reconhecimento de voz e no seletor (opção no topo) |
| Transcrição (Whisper) | `language="pt"` em `edit_transcribe.py`, `ingest_words.py`, `qa_cut.py` e `qa_edges.py` |
| Detecção de pausas/fillers | Prompts iniciais com vícios de linguagem em português (*"é, então, né, tipo assim…"*) |
| Agentes | `AGENTS.md` traduzido para orientar os agentes em pt-BR |
| `.gitignore` | Ignora apenas transcrições baixadas; documentação `.md` continua versionada |

> **Gravando em outro idioma?** Ajuste `language="pt"` nos scripts Python citados e escolha o idioma no seletor do teleprompter.

## Estrutura de pastas

```text
apps/                  Código do teleprompter e do Eyeline Edit
agents/                Instruções de papéis e handoffs
skills/                Modelos SKILL.md (sem configuração final)
config/                Estágios do workflow e preferências de exemplo
schemas/               Contratos JSON centrais
examples/              Exemplos sintéticos de JSON (sem projetos reais)
templates/             Árvore de projeto, pacote de design, briefs, prompts, boards HTML
tools/                 Scaffolding, demo, renderização, checagens de release
docs/                  Setup, arquitetura, formatos de dados, mídia e guias
```

Para gerar uma pasta de projeto completa:

```bash
python3 tools/init_project.py "/caminho/Meu Vídeo"
```

## Mantendo seu fork atualizado

O repositório original está configurado como `upstream`:

```bash
git fetch upstream
git merge upstream/main
```

Possíveis conflitos surgirão nos arquivos que traduzimos (`index.html`, scripts Python, `AGENTS.md`) — resolva mantendo as escolhas `pt`. Arquivos novos tendem a entrar sem conflito.

## Privacidade e dependências

Os apps rodam localmente. O reconhecimento de voz do navegador pode usar o serviço do fabricante do navegador; QR code e fontes carregam de CDNs públicas. Modelos Whisper e dependências Python baixam no primeiro uso. O modo de exibição na rede local (LAN) é opt-in e deve ser usado só em rede privada confiável.

## Licença e créditos

- Código e templates novos: **MIT**.
- Projeto original: [YouTube-AI-Video-Editing-System](https://github.com/sirioberati/YouTube-AI-Video-Editing-System), de Sírio Berati. A marca e os elementos visuais do autor original (TEIN) **não** fazem parte da concessão MIT; os direitos permanecem com o autor.
- Imagens e GIFs de demonstração: créditos em [docs/media/README.md](docs/media/README.md).
- Softwares e pesos de modelos de terceiros mantêm suas próprias licenças.
