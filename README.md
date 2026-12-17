<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Briefly-Logo-Kit/Briefly-Logo-Kit/07-redes-sociais/briefly-readme-escuro-1280x320.png">
    <img alt="Briefly" src="Briefly-Logo-Kit/Briefly-Logo-Kit/07-redes-sociais/briefly-readme-claro-1280x320.png" width="640">
  </picture>
</p>

<p align="center"><strong>Craft documentation. Deliver clarity.</strong></p>

# Briefly

Briefly é uma skill para agentes de IA que projeta, escreve, audita e mantém documentação de produto e de desenvolvedor: sites de documentação, help centers, referências de API, guias de início rápido, tutoriais e READMEs.

Inspirada nas boas práticas da documentação do Laravel, a skill é agnóstica de tecnologia e parte de uma regra simples: nada de inventar funcionalidades, comandos ou comportamento. Tudo é verificado na fonte da verdade (código, schemas, testes, UI) ou marcado como desconhecido.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| [`briefly-skill/briefly/SKILL.md`](briefly-skill/briefly/SKILL.md) | A skill: missão, regras, fluxo de trabalho e definição de pronto. |
| [`briefly-skill/briefly/references/page-templates.md`](briefly-skill/briefly/references/page-templates.md) | Modelos de página: guia, tutorial, conceito, referência e solução de problemas. |
| [`briefly-skill/briefly/references/quality-checklist.md`](briefly-skill/briefly/references/quality-checklist.md) | Checklist final de revisão. |

## Instalação

Copie a pasta `briefly-skill/briefly` para o diretório de skills do seu agente (a skill é o arquivo `SKILL.md` mais a pasta `references/`). Para o Claude Code:

```powershell
Copy-Item -Recurse briefly-skill\briefly "$HOME\.claude\skills\briefly"
```

## Licença

MIT. Veja [LICENSE](LICENSE).

## Identidade visual

Cores e tipografia da marca. Fontes gratuitas no Google Fonts: Instrument Sans e JetBrains Mono.

| Cor | Hex |
| --- | --- |
| Tinta | `#0A0C14` |
| Noite | `#1B0773` |
| Índigo | `#4E22FD` |
| Violeta | `#9455FD` |
| Orquídea | `#D188FD` |
| Névoa | `#ECE8FB` |
| Papel | `#F9F9F9` |
| Cinza | `#5B5D6B` |

