# YouTube Agent Skills para Codex

11 skills para apoiar a criação de conteúdo de vídeo: da ideia ao roteiro, título, miniatura, edição, SEO e análise de resultados. Adaptadas para o fluxo do Codex, com documentação em português brasileiro.

> Este projeto adapta o [YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill), de Jake Schincariol. As ferramentas Python e as fórmulas originais foram preservadas; nenhum conteúdo é publicado automaticamente.

## Requisitos

- Codex com suporte a Agent Skills;
- Python 3 para executar as ferramentas de análise;
- Git para clonar e atualizar o projeto.

As ferramentas originais utilizam a biblioteca padrão do Python. Não exigem credenciais ou uma API paga.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/humbertodeveloper/youtube-agent-skills-codex.git
cd youtube-agent-skills-codex
```

Abra a raiz do repositório no Codex. As skills estão em `.agents/skills/` e são descobertas pelo Codex como skills locais do projeto. Se necessário, inicie uma nova sessão após clonar ou atualizar.

Para incorporá-las a outro projeto, copie as pastas `.agents/skills/yt-*` e o arquivo `.agents/skills/LICENSE.youtube-agent-skill` para a pasta `.agents/skills/` do destino. Preserve os caminhos e não sobrescreva skills existentes sem revisar. Copie também `.agents/youtube/voice.example.md` se desejar personalizar a voz editorial.

## Skills disponíveis

| Comando | Função |
| --- | --- |
| `$yt-script` | Roteiros completos, 21 fórmulas de abertura e avaliação de hooks |
| `$yt-package` | Títulos, textos de miniatura e análise da combinação |
| `$yt-edit` | Sugestões de edição a partir de transcrições |
| `$yt-comment` | Triagem de comentários e sugestões de respostas |
| `$yt-plan` | Planejamento de conteúdo |
| `$yt-viral` | Identificação de vídeos fora da mediana do canal e referências |
| `$yt-retention` | Análise de dados de retenção exportados |
| `$yt-shorts` | Recortes e novos hooks para Shorts |
| `$yt-seo` | Títulos, descrições, tags e pesquisa |
| `$yt-chapters` | Capítulos a partir de transcrições com timestamps |
| `$yt-audit` | Auditoria de canal e priorização de melhorias |

## Exemplos de uso

Digite na conversa do Codex, dentro do projeto:

```text
$yt-script Crie um roteiro de 65 segundos para um quiz de adivinhação de frutas, em português brasileiro.
```

```text
$yt-package Sugira títulos e textos de capa para o roteiro aprovado.
```

```text
$yt-retention Analise o CSV de retenção deste vídeo e proponha ajustes para a próxima publicação.
```

Também é possível testar as ferramentas Python diretamente, da raiz do repositório:

```bash
python3 .agents/skills/yt-script/hookscore.py --hook "Can you guess all 5 fruit names before the timer runs out?"
python3 .agents/skills/yt-package/title.py --title "5 frutas para adivinhar" --thumb "VOCÊ CONSEGUE?"
```

## Perfil de voz editorial

Use [o modelo de perfil](.agents/youtube/voice.example.md) para registrar tom de voz, público, vocabulário e preferências editoriais. Salve a sua cópia como `.agents/youtube/voice.md`.

Esse arquivo é ignorado pelo Git por padrão. Não publique informações privadas nem transcrições que você não tenha autorização para compartilhar.

## Limitações

- Os roteiros e sugestões podem ser produzidos em português. As heurísticas lexicais dos scripts originais foram desenvolvidas sobretudo para inglês; pontuações em PT-BR são indicativas, não previsões de desempenho.
- Este projeto não realiza publicações automáticas, não exige acesso às credenciais de uma conta social e não garante viralização.
- Algumas skills dependem de insumos fornecidos pelo usuário, como transcrições e exportações do YouTube Studio.
- As ferramentas sugerem decisões editoriais; não renderizam vídeos nem criam arquivos de miniatura por si só.

## Atualização

```bash
git pull
```

## Licença e créditos

Distribuído sob a [licença MIT](LICENSE), com o aviso de copyright original preservado.

Projeto original: [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill), de Jake Schincariol, versão de origem [a2feb21](https://github.com/Jakeschincariol/youtube-agent-skill/commit/a2feb2104981a375ffd4f87ee04f4f5344ac43c6).

Adaptação para Codex: [humbertodeveloper](https://github.com/humbertodeveloper).
