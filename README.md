# AAExAuto

AA Fermata App with PT-BR (overlay/patch).

## Como aplicar no Fermata
Este repositório contém apenas os arquivos alterados (mínimo necessário) para o comportamento do **Android Auto Mirror**:

- Fluxo do espelhamento (permissões + cast) em `ProjectionActivity` e `ProjectionService`
- Fix de layout da barra de navegação no Android Auto
- PT-BR na lista de idiomas (via `MainActivityPrefs`)
- Permissões necessárias no manifest do módulo `auto` (`SYSTEM_ALERT_WINDOW`)

### Passo a passo
1. Faça checkout do código-fonte do Fermata na mesma versão base que você está usando (por exemplo `Fermata-2.0.0`).
2. Substitua os arquivos correspondentes pelos do diretório `fermata-overlay/`.
3. Confirme que o módulo `fermata/src/main/res/values-pt-rBR/` existe (para as strings do PT-BR).

