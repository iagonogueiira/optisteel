# OptiSteel

Otimização de reforço de pilares de concreto armado com perfis metálicos (cantoneiras e presilhas), baseada em Redes Neurais Artificiais.

**Aplicativo no ar:** _(inserir o link do GitHub Pages)_

## Como usar
1. Abra o link acima (ou o arquivo `index.html`) e clique em **Entrar no otimizador**.
2. Informe a carga desejada, a margem de segurança (sugestão: 150 kN) e os dados do pilar.
3. Se necessário, ajuste as premissas executivas na seção avançada.
4. Clique em **Otimizar reforço**, compare as alternativas e exporte em CSV ou PDF.

## Metodologia
- RNA (perceptron multicamadas, 7 camadas de 15 neurônios, ReLU) que prevê a carga última Pu, treinada com 160 ensaios (117 configurações), com separação treino/teste por configuração.
- Teste (33 ensaios): R² = 0,9446; RMSE = 202,91 kN; MAE ≈ 150 kN; MAPE = 8,41%.
- Busca exaustiva nas combinações de cantoneiras comerciais (ArcelorMittal e Gerdau), presilhas em barra chata e espaçamentos, retornando as soluções não dominadas em massa de aço e Pu.

## Limitações
- Válido para pilares íntegros: não considera carbonatação, desplacamento do cobrimento, corrosão, perda de seção ou expansão das armaduras.
- Fora da faixa experimental há extrapolação (o aplicativo emite alertas).
- Ferramenta de apoio ao pré-dimensionamento. Pu é uma estimativa sem coeficientes de segurança e não substitui verificações normativas, projeto executivo ou validação experimental.

## Créditos
- Desenvolvimento: Iago Nogueira Pessoa (Graduando em Engenharia Civil, UFPB)
- Orientação: Prof. Hidelbrando José Farkat Diógenes (UFPB)
- Realização e apoio institucional: UFPB e CBCA, Programa de Bolsa de Iniciação Científica CBCA (2026)

© 2026 Iago Nogueira Pessoa, Hidelbrando José Farkat Diógenes, UFPB e CBCA. Todos os direitos reservados. Uso destinado a fins acadêmicos e de apoio ao pré-dimensionamento estrutural.

## Arquivos
`index.html` (estrutura), `style.css` (estilos e impressão), `modelo_rna.js` (parâmetros e catálogo), `app.js` (lógica) e `assets/` (logos).

## Publicação
Envie o conteúdo do ZIP para a raiz do repositório e ative **Settings → Pages → Deploy from a branch → main / (root)**.
