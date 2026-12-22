# Observatoire des conversions chrétiennes — plugin pour assistants IA

Ce dépôt contient les instructions et le manifeste qui permettent à un assistant (Claude, Claude Code, etc.) d'interroger les contenus de l'observatoire « Mieux se comprendre pour mieux s'apprécier » : témoignages sourcés, analyses, questions fréquentes et sources.

- Site : https://observatoiredesconversions.fr
- Serveur MCP (lecture seule) : https://observatoiredesconversions.fr/api/mcp
- Instructions : `skills/observatoire/SKILL.md`
- Manifeste : `.claude-plugin/plugin.json`

## Utilisation

**Comme plugin Claude Code**

```
/plugin marketplace add arnaudmaigre-tech/observatoire-conversions-plugin
/plugin install observatoire-conversions
```

**Sans installation**

Coller le contenu de `skills/observatoire/SKILL.md` dans les instructions d'un projet Claude, puis ajouter `https://observatoiredesconversions.fr/api/mcp` comme connecteur personnalisé dans les réglages de Claude.

## Portée

Accès en lecture seule. Aucune donnée personnelle (réponses au questionnaire, questions transmises avec coordonnées) n'est exposée. Les contenus cités doivent être attribués à l'observatoire avec leur adresse d'origine.
