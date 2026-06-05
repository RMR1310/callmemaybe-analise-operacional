# Análise de Eficiência Operacional — CallMeMaybe  
## Projeto Final — Implementação

## Objetivo do Projeto
O objetivo deste projeto é identificar operadores ineficientes no serviço de telefonia virtual CallMeMaybe, utilizando dados reais de uso do sistema. A empresa busca melhorar a qualidade do atendimento e reduzir perdas operacionais, identificando padrões de comportamento que indiquem baixa eficiência.

Um operador é considerado ineficiente quando apresenta:
- Alta taxa de chamadas perdidas  
- Tempo de espera elevado nas chamadas recebidas  
- Baixo volume de chamadas ativas (para operadores de saída)

Além disso, analisamos o comportamento dos clientes por plano tarifário, identificando padrões de uso e possíveis oportunidades de otimização comercial.

---

## Conjuntos de Dados Utilizados

### **1. telecom_dataset_us.csv**  
Dados operacionais de chamadas (entrada, saída, internas, duração, espera, operador).

### **2. telecom_clients_us.csv**  
Informações dos clientes e seus planos tarifários.

### **3. dados_uso_plano_telecom.csv**  
Base adicional contendo número de chamadas por cliente e plano tarifário.

---

## KPIs Analisados

### **KPIs de Uso por Cliente e Plano Tarifário**
- Distribuição de Chamadas por Cliente  
- Heavy Users por Plano Tarifário  
- Total de Usuários por Plano Tarifário  
- Média de Chamadas por Plano Tarifário  

### **KPIs de Duração das Chamadas**
- Impacto dos Valores Extremos na Média da Duração  
- Boxplot da Duração das Chamadas (com e sem outliers)  
- Distribuição da Duração das Chamadas  

### **KPIs Operacionais (Eficiência dos Operadores)**
- Taxa de Chamadas Perdidas  
- Tempo Médio de Espera  
- Volume de Chamadas Ativas  
- Índice Composto de Ineficiência  

---

## Testes Estatísticos
Foram aplicados testes estatísticos para validar hipóteses relacionadas ao comportamento dos operadores e dos clientes, garantindo robustez nas conclusões.

---

## Entregáveis
- Notebook completo com código, análises e conclusões  
- Relatório final em PDF no formato CAR (Challenge – Actions – Results)

---

## Estrutura do Notebook
1. Introdução  
2. Carregamento dos dados  
3. Diagnóstico  
4. Limpeza e processamento  
5. KPIs tarifários  
6. KPIs operacionais  
7. Testes estatísticos  
8. Identificação dos operadores ineficientes  
9. Conclusões finais  
10. Link para o PDF  

