<div align="center">

<img src="icons/icon-192.png" width="96" alt="Ícone do Pomodoro, um tomate">

# Pomodoro

**Um timer de foco bonito, com fundos para escolher e música do YouTube.**

[**Abrir o site**](https://zhujaxuen.github.io/pomodoro/)

![HTML](https://img.shields.io/badge/HTML%20%2B%20CSS%20%2B%20JS-sem%20depend%C3%AAncias-e4382b)
![GitHub Pages](https://img.shields.io/badge/hospedado%20no-GitHub%20Pages-2ea44f)

<img src="docs/desktop-limpo.jpg" alt="Pomodoro no computador, com uma foto noturna de Shanghai ao fundo" width="820">

</div>

---

## O que é a técnica Pomodoro?

Você trabalha em blocos curtos e focados, separados por pausas:

1. Escolha uma tarefa.
2. Foque por **25 minutos**, sem interrupções.
3. Descanse **5 minutos**.
4. A cada **4 blocos**, faça uma pausa longa de **15 minutos**.

O site cuida da contagem e troca de modo sozinho. Você só precisa apertar **Iniciar**.

## Como usar

| Quero... | Faça isto |
|---|---|
| Começar ou pausar | Botão **Iniciar / Pausar** ou a **barra de espaço** |
| Recomeçar o tempo | Botão **Reiniciar** |
| Trocar de modo | **Foco**, **Pausa curta** ou **Pausa longa** no topo |
| Anotar a tarefa | Campo "No que você vai trabalhar?" |
| Mudar o fundo, a música, a chuva ou os tempos | Botão **☰ Menu** (já vem aberto em telas grandes) |

Quando o tempo acaba, o site toca um aviso, mostra uma notificação (se você permitir) e passa para o próximo modo. Depois de 4 focos seguidos, a pausa longa vem automaticamente.

## Recursos

### Fundos
- **13 opções prontas**: 2 fotos de Shanghai, 1 pintura em tinta nanquim, 4 paisagens ilustradas, 5 degradês e um fundo animado que muda de cor conforme o modo.
- **Suas próprias imagens**: envie até 8 fotos em **Adicionar imagem**. Elas são reduzidas para 1600 px e ficam guardadas só no seu navegador, nunca em um servidor.
- O texto se adapta ao fundo: letras claras nos escuros e escuras nos claros.

<div align="center">
<img src="docs/desktop.jpg" alt="Menu lateral aberto com a lista de fundos" width="820">
</div>

### Música e sons
- **Já começa com lofi**: é só tocar em **Iniciar** e a música do [Lofi Girl](https://www.youtube.com/@LofiGirl) toca ao vivo. Há três atalhos prontos: *Lofi: estudar*, *Lofi: relaxar* e *Lofi: Japão* (lofi japonês, combina com os fundos asiáticos). Se uma transmissão sair do ar, o site tenta outra sozinho.
- **Som de chuva** gerado no próprio site, sem arquivo de áudio, com controle de volume. Dá para usar sozinho ou junto com o lofi.
- Quer outra coisa? Cole o link de **qualquer vídeo ou playlist do YouTube** e o player aparece abaixo do timer.
- Com **Tocar no foco e pausar com o timer** marcada, o som acompanha o seu ritmo: começa quando você inicia o foco e para quando você pausa ou entra na pausa.
- Os navegadores não deixam sites tocarem som sozinhos. Por isso o som começa no primeiro toque em **Iniciar**, e não ao abrir a página.

### Seu jeito
- **Tempos configuráveis** para foco, pausa curta e pausa longa.
- **Contador de pomodoros do dia**, que zera sozinho no dia seguinte.
- Tarefa, tempos, fundo e música **lembrados** na próxima visita.
- O tempo aparece **na aba do navegador**, para você acompanhar em outra janela.

### Celular
<table>
<tr>
<td width="230"><img src="docs/mobile.jpg" alt="Pomodoro no celular" width="220"></td>
<td>

- Layout adaptado a telas pequenas, com botões grandes para tocar.
- O menu abre por cima da tela e **fecha ao tocar fora dele**.
- A **tela não apaga** enquanto o timer roda (nos navegadores que permitem).
- Pode ser **instalado na tela inicial** como se fosse um app: no iPhone, *Compartilhar → Adicionar à Tela de Início*; no Android, *menu do navegador → Instalar app*.

</td>
</tr>
</table>

## Privacidade

Tudo roda no seu navegador. Não há contas, cadastro, anúncios nem servidor guardando dados. Tarefa, tempos, contador e imagens enviadas ficam no armazenamento local do navegador, e quem abre o site em outro aparelho começa do zero. Só o player do YouTube se conecta ao YouTube. A chuva é gerada no seu aparelho e não baixa nada.

## Rodar no seu computador

Baixe o repositório e, dentro da pasta, rode um servidor local (precisa do [Python](https://www.python.org/)):

```bash
python -m http.server 8000
```

Depois abra http://localhost:8000. Abrir o `index.html` com duplo clique também funciona, mas o player do YouTube não carrega assim, porque o YouTube exige um endereço de site.

## Personalizar

Tudo está no `index.html`, sem etapa de build.

| Quero... | Onde mexer |
|---|---|
| Mudar os tempos padrão | Objeto `cfg`, no começo do script (`focus`, `short`, `long`) |
| Adicionar um fundo fixo | Coloque a imagem em `fundos/` e acrescente uma linha na lista `BG` |
| Mudar as cores de cada modo | Variáveis `--c1` a `--c6` e `--bg`, no CSS |
| Trocar o ícone | Arquivos em `icons/` e `favicon.ico` |
| Mudar a prévia ao compartilhar o link | `og-image.jpg` (1200 × 630) e as tags `og:` no cabeçalho |

## Estrutura

```
├── index.html              # o site inteiro (HTML, CSS e JS)
├── manifest.webmanifest    # permite instalar na tela inicial
├── favicon.ico
├── og-image.jpg            # imagem da prévia no WhatsApp e redes
├── icons/                  # ícones do site
├── fundos/                 # fotos e ilustrações de fundo
└── docs/                   # capturas de tela deste README
```

## Publicar no GitHub Pages

1. Envie os arquivos para a branch `main`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Em um ou dois minutos o site estará em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Se mudar o endereço, atualize a URL nas tags `og:` e `canonical` do `index.html`, para a prévia do link continuar certa.

## Créditos

- Fotos de Shanghai: autoria do dono do repositório.
- Paisagens ilustradas, ícone e imagem de prévia: criados para este projeto.
- Fonte [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque), pelo Google Fonts.
