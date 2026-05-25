# Report Schema — SRE Observability Analysis
# Este arquivo define a estrutura do report.md gerado pelo @sre
# O @iu_click usa este schema para renderizar o relatório final

---

## 1. Ecossistema da Plataforma

### 1.1 Grafo de Dependências Downstream
> Começa em fc6-autorizador-authorization e traça todos os serviços abaixo

```
fc6-autorizador-authorization
├── fc6-order-service
│   ├── [fila] fc6-order-events
│   │   └── fc6-order-worker
│   └── fc6-inventory-service
├── fc6-payment-service
│   ├── [fila] fc6-payment-events
│   │   └── fc6-notification-worker
│   └── fc6-audit-service
└── ...
```

### 1.2 Inventário de Recursos por Célula
| Célula | Serviços | Filas SQS | Clusters EKS |
|--------|----------|-----------|--------------|
| cell-01 | N | N | N |
| cell-02 | N | N | N |

### 1.3 Fluxos de Mensagens Detectados
| Produtor | Fila | Consumidor | DLQ? |
|----------|------|------------|------|
| fc6-order-service | fc6-order-events | fc6-order-worker | sim |

---

## 2. Análise de Comportamento (Últimas 24h)

### 2.1 Latência por Serviço
| Serviço | p50 | p95 | p99 | Anomalia? |
|---------|-----|-----|-----|-----------|
| fc6-autorizador-authorization | Xms | Xms | Xms | não |

### 2.2 Error Rate por Serviço
| Serviço | Taxa | Threshold sugerido | Estratégia |
|---------|----|-------------------|------------|
| fc6-order-service | X% | Y% | SLO burn rate |

### 2.3 Runtime Go — Sinais de Risco
| Serviço | Goroutines | Heap | GC Pause | Risco |
|---------|-----------|------|----------|-------|
| fc6-payment-service | N | Xmb | Xms | baixo |

### 2.4 Consumer Lag por Fila
| Fila | Mensagens visíveis | Age of oldest msg | Status |
|------|-------------------|-------------------|--------|
| fc6-order-events | N | Xs | ok |

---

## 3. Correlações Identificadas

### 3.1 Dependências Críticas
> Serviços onde uma falha propaga para múltiplos downstream

- **fc6-autorizador-authorization** → impacta todos os serviços da plataforma
- **fc6-payment-service** → impacta fc6-notification-worker e fc6-audit-service

### 3.2 Anomalias Detectadas nas Últimas 24h
| Serviço | Métrica | Comportamento | Causa provável |
|---------|---------|---------------|----------------|
| - | - | - | - |

### 3.3 Padrões de Risco
> Sinais que merecem atenção mesmo sem anomalia ativa

---

## 4. Monitors Propostos

### 4.1 Resumo por Serviço
| Serviço | Monitors | Estratégia | FP Rate simulado |
|---------|----------|------------|-----------------|
| fc6-order-service | N | threshold | X% |

### 4.2 Detalhamento por Monitor

#### fc6-autorizador-authorization
```
Monitor: [cell-01] fc6-autorizador-authorization · latência p99
Tipo: anomaly detection
Query: avg(last_15m):anomalies(avg:trace.web.request.duration{...})
Warning: -
Critical: 1 desvio
Razão: CV alto — comportamento volátil nas últimas 24h
```

### 4.3 Monitors Rejeitados (FP rate alto)
| Monitor | FP Rate | Motivo |
|---------|---------|--------|
| - | - | - |

---

## 5. Terraform — Monitors para Aplicar

> Arquivo gerado: `outputs/datadog_monitors.tf`
> Revisar antes de executar `terraform apply`

```hcl
resource "datadog_monitor" "exemplo" {
  # conteúdo gerado automaticamente
}
```

---

## 6. Próximos Passos

### Imediato
- [ ] Revisar monitors propostos na seção 4
- [ ] Validar FP rates simulados
- [ ] Executar `terraform apply` após aprovação

### Curto prazo (após 7 dias de histórico)
- [ ] Recalcular baseline com janela de 7 dias
- [ ] Ajustar monitors com FP rate > 5%
- [ ] Adicionar composite monitors cross-cell

### Médio prazo
- [ ] Expandir para 30 dias de baseline
- [ ] Implementar SLO burn rate por serviço crítico
- [ ] Configurar anomaly detection sazonal
