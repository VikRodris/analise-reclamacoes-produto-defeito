# analise-reclamacoes-produto-defeito
Projeto de analise de causas de reclamações de clientes usando Ishikawa, Pareto e 5W2H

# Análise de Causas de Reclamações de Clientes sobre "Produto com Defeito"

## 📌 Sobre o projeto

Projeto simulado de análise de qualidade em uma loja de e-commerce de pequeno porte.
O objetivo foi identificar as causas raiz das reclamações por "produto com defeito"
e propor um plano de melhoria para reduzir esse volume em 50% em 90 dias.

> **Nota:** Os dados são fictícios, baseados em um cenário comum de e-commerce,
> com finalidade exclusivamente demonstrativa de aplicação de ferramentas da qualidade.

## 🎯 Problema

- Taxa de reclamações por "produto com defeito": **25/mês** (62,5% do total de reclamações)
- Meta: reduzir para **≤12/mês** em 90 dias
- Impacto: custo de reenvio, perda de reputação, aumento de devoluções

## 🛠️ Ferramentas utilizadas

| Ferramenta | Aplicação |
|------------|-----------|
| Diagrama de Ishikawa | Levantamento de causas em 6 categorias |
| Pareto | Priorização das categorias de defeito |
| 5 Porquês | Identificação da causa raiz |
| 5W2H | Plano de ação |
| PDCA | Estrutura geral do projeto |

## 🔍 Análise de causas

### Diagrama de Ishikawa (resumo)

| Categoria | Causas potenciais |
|-----------|-------------------|
| Mão de obra | Falta de treinamento da equipe de embalagem; conferência inadequada |
| Máquina/Equipamento | Testes de qualidade inexistentes antes do despacho |
| Material | Matéria-prima de baixa qualidade; lotes sem inspeção de recebimento |
| Método | Ausência de procedimento padrão de inspeção |
| Medição | Não há registro sistemático de defeitos; indicadores não acompanhados |
| Meio ambiente | Armazenamento inadequado (umidade, empilhamento) |

### Pareto (dados simulados)

| Categoria do defeito | Frequência | % | % Acumulado |
|----------------------|------------|---|-------------|
| Funcional (não liga/não carrega) | 13 | 52% | 52% |
| Embalagem danificada | 5 | 20% | 72% |
| Estético (riscos/manchas) | 4 | 16% | 88% |
| Especificação errada | 2 | 8% | 96% |
| Outros | 1 | 4% | 100% |

**Conclusão:** 72% dos defeitos concentram-se em **funcional** e **embalagem** — priorizar essas duas categorias.

![Gráfico de Pareto](imagens/pareto.png)

### 5 Porquês (causa raiz)

1. Por que o cliente recebe produto com defeito funcional?
   → Porque o produto sai do estoque sem teste de funcionamento.
2. Por que sai sem teste?
   → Porque não existe procedimento de inspeção antes do envio.
3. Por que não existe procedimento?
   → Porque a empresa nunca padronizou o fluxo de conferência.
4. Por que nunca padronizou?
   → Porque não há responsável formal pela qualidade nem indicador de defeitos.
5. Por que não há responsável/indicador?
   → Porque a gestão nunca priorizou controle de qualidade — **causa raiz**.

## 📋 Plano de melhoria (5W2H)

| O quê | Por quê | Quem | Quando | Onde | Como | Quanto |
|-------|---------|------|--------|------|------|--------|
| Criar checklist de inspeção antes do envio | Garantir que produtos funcionais sejam testados | Analista de qualidade | Semana 1 | Expedição | Checklist com 5 itens: liga, carrega, acessórios, embalagem, etiqueta | R$ 0 |
| Treinar equipe de expedição | Assegurar adesão ao procedimento | Analista + supervisor | Semana 2 | Sala de reunião | Treinamento de 1h com simulação | R$ 0 |
| Classificar reclamações por categoria e lote | Identificar fornecedor problemático | Analista | Semana 1-2 | Planilha | Planilha com categorias e lotes | R$ 0 |
| Implementar registro de defeitos por lote | Rastrear origem do problema | Analista | Semana 2 | Planilha | Formulário simples de registro | R$ 0 |
| Revisar critérios de aceitação com fornecedores | Reduzir defeitos na origem | Analista + compras | Semana 3-4 | Reunião online | Enviar checklist de recebimento aos fornecedores | R$ 0 |

## ✅ Resultados (simulados)

| Indicador | Antes | Depois (4 semanas) | Variação |
|-----------|-------|---------------------|----------|
| Reclamações por "produto com defeito" | 25/mês | 11/mês | ↓56% |
| Defeitos funcionais | 13/mês | 5/mês | ↓62% |
| Defeitos de embalagem | 5/mês | 2/mês | ↓60% |
| Taxa de conformidade na inspeção | Não medido | 92% | — |

**Análise:** A meta de redução de 50% foi atingida (56%). A maior queda foi em defeitos funcionais, confirmando que a ausência de teste antes do envio era a principal causa raiz.

## 📈 Padronização e próximos passos

- Transformar o checklist em **Procedimento Operacional Padrão (POP)**
- Incluir o registro de defeitos no **controle de documentos**
- Definir **indicador mensal** de reclamações por categoria (meta: ≤12/mês)
- Estender a análise para **devoluções**
- Avaliar **custo da não qualidade**
- Propor **auditoria de recebimento** para fornecedores com mais defeitos

## 💡 Aprendizados

- Qualidade começa com **dados organizados** e um **procedimento simples, mas executado de forma consistente**
- Ferramentas da qualidade são mais eficazes quando combinadas (Ishikawa → Pareto → 5 Porquês → 5W2H)
- A causa raiz muitas vezes está na **falta de padronização**, não em falhas individuais

## 📂 Estrutura do repositório

├── README.md ← este arquivo
├── dados/
│ └── reclamacoes.csv ← planilha simulada de reclamações
└── imagens/
├── ishikawa.png ← diagrama de Ishikawa
└── pareto.png ← gráfico de Pareto

## 🔗 Autor

**Victor Alves do Carmo Rodrigues**
- GitHub: [VikRodris](https://github.com/VikRodris/analise-reclamacoes-produto-defeito)
- E-mail: rodrigueswp2@email.com