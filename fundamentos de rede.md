# Dia 01 — Fundamentos de Redes (TCP/IP, DNS e Portas)

**Data:** 21/12/2026  
**Objetivo:** Revisar a arquitetura de redes (OSI e TCP/IP), praticar comandos básicos de diagnóstico no Windows (PowerShell) e documentar um troubleshooting real de DNS.

---

## 1. Teoria Estudada
- **Modelo OSI (7 camadas)** vs. **Modelo TCP/IP (4/5 camadas)**
- **Encapsulamento** de dados entre camadas
- Diferença entre **TCP** (orientado à conexão, confiável) e **UDP** (sem conexão prévia, mais rápido)

---

## 2. Prática no Terminal (PowerShell)

### Comandos executados
| Comando | Objetivo | Camada (TCP/IP) |
| :--- | :--- | :--- |
| `ipconfig` | Verificar IP local, máscara de sub-rede e gateway padrão | Internet / Rede |
| `ping 8.8.8.8` | Testar conectividade externa direta por IP (sem depender de DNS) | Internet |
| `nslookup google.com` | Testar resolução de nomes (DNS) | Aplicação |
| `netstat -an` | Listar portas abertas (`LISTENING`) e conexões ativas (`ESTABLISHED`) | Transporte |

### Troubleshooting Real — Falha de DNS (`Query refused`)
- **Problema:** Ao executar `nslookup google.com`, o servidor DNS padrão em IPv6 (`2804:ce4:3000:1:198:18:18:18`) apareceu como `UnKnown` e retornou **`Query refused`**.
- **Teste de isolamento:** Executei a consulta forçando o servidor DNS público do Google:
  ```text
  nslookup google.com 8.8.8.8