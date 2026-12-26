# FiveDays REA — Relatórios da comunidade

Central pública de evidências revisadas de treinamento voluntário em programação geral e avaliação do FiveDays.

- Aplicativo: https://github.com/vhdepaula062-ai/FiveDays-REA-Community-Preview
- Relatórios: https://github.com/vhdepaula062-ai/FiveDays-Community-Training-Reports
- Guia: [TREINAMENTO.md](https://github.com/vhdepaula062-ai/FiveDays-REA-Community-Preview/blob/main/TREINAMENTO.md)

## Como contribuir
1. Leia o guia e o plano de treino do aplicativo. Use dados sintéticos ou licenciados e autorizados; separe treino, retenção e casos inéditos.
2. Se usar Colab ou Kaggle, confirme GPU, custo e dados antes de iniciar. Preserve a base e produza um checkpoint candidato separado.
3. Preencha o modelo de relatório abaixo com evidências reais; não simule métricas nem omita regressões.
4. Revise e remova informações privadas. Faça um fork deste repositório e um branch; crie um arquivo em reports/SEU-USUARIO/AAAA-MM-DD-RODADA.md. Abra um pull request para main.
5. Aguarde a revisão. Aceitar um relatório não significa aceitar os pesos. O mantenedor valida base, revisão, licença, hash, retenção e casos inéditos antes de decidir sobre candidatos.

## Modelo de relatório
- ID da rodada e data:
- Linguagem e tarefa sintética:
- Modelo-base/revisão e checkpoint anterior:
- Configuração, GPU e passos reais de otimização:
- Dados de treino, retenção e holdout (contagens, licença):
- Base / anterior / candidato: acertos no mesmo conjunto e casos inéditos:
- Regressões e limitações:
- Hash SHA-256 dos artefatos (sem anexar pesos):
- Resultado: candidato pendente / reprovado / aprovado pelo mantenedor:

## Regras de publicação
Este repositório é público. Não publique senhas, chaves, conversas privadas, logs brutos, arquivos pessoais, projetos de clientes, pesos, binários, scripts de execução ou conteúdo sem permissão. Não monitore outros aplicativos e não execute conteúdo de PRs. Apenas métricas agregadas e exemplos sintéticos revisados. Não conceda acesso de escrita à main; não faça merge ou promoção automática de pesos. Não submeta testes de exploração ou outros fluxos ofensivos.

## Prompt para seu Dot, Codex ou outra LLM
Você é meu professor de programação geral para o FiveDays. Leia o TREINAMENTO.md e training-plan.json no repositório do aplicativo acima. Prepare exercícios sintéticos em Python, JavaScript, TypeScript, Rust, C, C++, C#, Java, Kotlin, Go, SQL, HTML e CSS, com foco em aplicações benignas, contratos, testes, integração e build. Separe treino de retenção e holdout. Planeje o notebook privado do Google Colab; confirme comigo dados, modelo, GPU, custo e execução. Compare base, checkpoint anterior e candidato nos mesmos testes e registre passos de otimização reais, hashes e regressões. Não execute código desconhecido, não acesse dados de outros aplicativos e preserve pesos originais. Gere o relatório usando o modelo acima; após minha revisão e aprovação, faça uma contribuição por fork/branch e pull request neste repositório de relatórios. Informe o link do PR e o resumo de resultados. Nenhuma publicação sem revisão nem alteração automática da main ou dos pesos oficiais.
