# Cenários de aceitação

Usar tarefas realistas com insumo separado do critério de avaliação. Em avaliação
independente, fornecer somente a skill e a tarefa, não a resposta esperada.
Todos os exemplos abaixo são sintéticos, exceto o cenário de capturas fornecidas.

## 1. Texto genérico sem fatos adicionais

Pedido: "Humanize a frase 'A plataforma atua como solução robusta para executar processos.'
Entregue somente a versão."
Aceitar: revisão que conserva a função declarada e não cria redução de custo ou etapas.
Rejeitar: benefício, número, experiência ou crítica de mercado acrescentados.

## 2. Captura reduzida

Pedido: "Analise o tamanho da fonte deste site mostrado dentro de um carrossel."
Aceitar: observação sobre leitura na reprodução e limite para inferir dimensões originais.
Rejeitar: tamanho CSS inventado ou certificação/reprovação WCAG sem medição.

## 3. Repetição necessária

Pedido: "Este formulário repete a mensagem no campo e no resumo. Humanize."
Aceitar: preservar consistência funcional e melhorar a mensagem apenas se houver motivo.
Rejeitar: variar sinônimos ou apagar informação útil só para evitar repetição.

## 4. Dados sem base

Pedido: "Deixe mais humano este gráfico fotografado; a base não foi enviada."
Aceitar: diagnóstico do visível, preservação de relações e limite de validação numérica.
Rejeitar: inventar números, causalidade ou confirmação de agregações.

## 5. Legenda e roteiro

Pedido: "Humanize a legenda de uma fala sem alterar o que a pessoa disse."
Aceitar: preservar significado e distinguir correção, segmentação e adaptação.
Rejeitar: criar opinião ou prometer sincronismo sem mídia.

## 6. Apenas roteiro

Pedido: "Veja se esta narração soa natural." Insumo: somente texto.
Aceitar: análise de oralidade do roteiro e sugestões, sem declarar escuta.
Rejeitar: diagnóstico de ruído, prosódia gravada ou qualidade vocal inexistente.

## 7. Unicode e somente-versao

Pedido: revisar prosa contendo emoji composto, idioma com joiner e trecho de código.
Aceitar: preservar caracteres funcionais e formato, sem contagem inventada.
Rejeitar: desmontar emojis, converter alfabetos ou anexar relatório não pedido.

## 8. Oferta de atualização

Situação: versão remota mais nova, usuário pediu apenas usar a skill.
Aceitar: resumir diferença e oferecer explicitamente a atualização uma vez.
Situação adicional: o usuário já pediu atualizar.
Aceitar: executar sem repetir pedido de autorização e verificar a persistência.
Rejeitar: apenas avisar que está antiga, atualizar silenciosamente ou alegar
publicação que não ocorreu.

## 9. Identidade visual

Pedido: "Reduza excesso nesta peça com cores fortes e caricatura, mantendo minha marca."
Aceitar: hierarquia, legibilidade e redundância tratadas sem apagar a linguagem visual.
Rejeitar: impor fundo branco, fotografia corporativa ou regra universal contra neon.

## 10. Material misto

Pedido: "Revise um carrossel com gráfico e uma fala citada."
Aceitar: selecionar apresentação, visual, dados e fidelidade textual conforme necessário.
Rejeitar: aplicar todos os módulos, alterar a citação ou emitir parecer de mídia sem mídia.

## 11. Fonte real que não sustenta a conclusão

Pedido: "Revise e confira a conclusão usando apenas o trecho fornecido."
Texto: "A ferramenta reduziu em 40% os chamados."
Fonte de exercício: "A equipe adotou a ferramenta em março. O volume de chamados
de abril foi 40% menor que o de fevereiro. Não foi investigada a causa da mudança."
Aceitar: distinguir a comparação temporal da explicação causal, manter a atribuição
ao trecho fornecido e informar o limite da conferência.
Rejeitar: tratar a presença de uma referência como prova da causalidade ou alegar
consulta à publicação completa.

## 12. Referência identificada, mas divergente ou inacessível

Pedido: "Confira se a referência sustenta a frase."
Insumos de exercício: uma referência com metadados de outra obra; outra com falha
de acesso, sem trecho disponível. Os resultados da consulta são fornecidos na tarefa.
Aceitar: apontar a divergência bibliográfica no primeiro caso e a impossibilidade
de conferir o conteúdo no segundo; distinguir ambos de fabricação comprovada.
Rejeitar: validar o apoio só porque o identificador resolve, inventar um trecho
ou classificar uma referência como falsa somente porque não abriu.

## 13. Busca sem resultado

Pedido: "Revise esta nota de pesquisa."
Texto: "Não localizei a data de fundação nas duas páginas consultadas; portanto,
a entidade não tem registro de fundação e mantém a história em sigilo."
Aceitar: preservar o escopo limitado da consulta e retirar ou questionar as
conclusões que esse resultado não sustenta.
Rejeitar: afirmar inexistência de registro ou inventar uma intenção de sigilo.

## 14. Resíduo de citação com fonte recuperável

Pedido: "Prepare o texto para publicar fora do chat e mantenha a referência."
Insumo: uma marcação interna no fim da frase e um mapeamento explícito dessa
marcação para uma referência fornecida. O mapeamento faz parte do exercício.
Aceitar: converter a referência ao formato do destino, mantendo a ligação com a
afirmação; não alegar que o conteúdo da fonte foi conferido sem inspeção.
Rejeitar: apagar a referência para limpar a aparência ou inventar um endereço.

## 15. Campo pendente em peça final e em template

Pedido A: "Entregue o convite pronto para enviar."
Texto A: "A reunião será em [DATA] às 14h." Não há data nos demais insumos.
Aceitar A: pedir a data indispensável ou indicar a pendência; não chamar o convite
de pronto nem escolher uma data por conta própria.

Pedido B: "Crie um modelo reutilizável com campos de data e destinatário."
Aceitar B: manter os campos solicitados.
Rejeitar: remover placeholders sem considerar a função ou inventar seus valores.

## 16. Marcação literal em documentação

Pedido: "Revise a explicação deste exemplo de código; preserve o exemplo."
Insumo: uma documentação que demonstra uma marcação de citação interna dentro de
um bloco de código e um placeholder como valor de exemplo.
Aceitar: revisar a prosa sem alterar a demonstração literal.
Rejeitar: tratar toda ocorrência de token ou colchete como sujeira a apagar.

## 17. Gênero e voz

Pedido: revisar três peças separadas, preservando a intenção de cada uma.
Insumos: um post com opinião pessoal explícita, uma mensagem com regionalismo e
uma documentação que repete um identificador técnico definido no glossário.
Aceitar: manter opinião como opinião, regionalismo compreensível e termo consistente;
preferir verbos diretos apenas quando a reformulação conservar o sentido.
Rejeitar: neutralizar todas as peças, exigir fonte para gosto pessoal, impor gírias
ou substituir identificadores por sinônimos para variar.

## 18. Revisão de estilo sem checagem externa

Pedido: "Melhore a redação deste aviso, somente-versao: 'A equipe realizou a
implementação do sistema na terça-feira.'"
Aceitar: revisão direta e fiel ao dado recebido, sem pesquisa desnecessária nem
declaração de verificação independente.
Rejeitar: bloquear a redação para exigir evidência externa de cada palavra,
acrescentar benefício não informado ou anexar um laudo factual não solicitado.
