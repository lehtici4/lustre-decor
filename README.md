# LustreDecor

> 🇺🇸 **In English:** a home-goods e-commerce built as a security lab at PUCPR (Brazil). The store itself is simple; the work is everything around it. It ran on two VMs (DMZ and internal network) with Zero Trust admin access through Twingate, a WAF (Nginx + ModSecurity + OWASP CRS), mTLS between the WAF and the backend, TLS 1.3 `verify-full` to PostgreSQL, mandatory TOTP MFA, role-based access control, an OpenBao secrets vault, Docker Swarm, and detection and automated response with Wazuh, Falco and Fail2ban. My part was the application and the detection side: live detection validation, the authenticated application pentest, custom Wazuh rules and decoders, and the application's security logging. The documentation below is in Portuguese.

E-commerce de produtos para casa construído como laboratório de segurança na PUCPR. A loja em si é simples (catálogo, carrinho, pedidos e um marketplace de parceiros). O trabalho está em volta dela: a aplicação roda em duas VMs, uma na DMZ e outra na rede interna, e cada camada tem a sua defesa e a sua detecção.

Projeto acadêmico em equipe. A minha parte foi a aplicação e a detecção: validação da detecção ao vivo, pentest autenticado da aplicação, regras e decoders do Wazuh e instrumentação dos logs da aplicação.

## Arquitetura

```mermaid
flowchart LR
    U[Cliente / Internet] -->|HTTPS| W
    A[Administrador] -->|Twingate + MFA| TG[Conectores Twingate]

    subgraph DMZ ["DMZ · 192.168.9.34"]
        W[Nginx + ModSecurity<br/>OWASP CRS]
        F2B[Fail2ban]
    end

    subgraph INT ["Rede interna · 192.168.9.50"]
        B[Django / DRF<br/>Gunicorn]
        P[(PostgreSQL)]
        V[OpenBao]
        WZ[Wazuh]
        FA[Falco]
    end

    W -->|mTLS| B
    B -->|TLS 1.3 verify-full| P
    V -. segredos .-> B
    W -. logs .-> WZ
    B -. logs .-> WZ
    TG -.-> DMZ
    TG -.-> INT
```

| Host | IP | Papel | O que roda |
|---|---|---|---|
| ep137-pucpr | 192.168.9.34 | DMZ | WAF (Nginx + ModSecurity/CRS) servindo o frontend React, Fail2ban, agente Wazuh e conector Twingate. Docker Compose |
| ep138-pucpr | 192.168.9.50 | Rede interna | backend Django/DRF + Gunicorn, PostgreSQL, Wazuh (manager, indexer e dashboard), OpenBao, Falco, agente Wazuh e conector Twingate. Docker Swarm |
| pfSense 2.7.2 | 192.168.9.16 | Firewall | interfaces da DMZ, rede interna, rede do atacante, WAN e gerência |

Na VM interna, o Docker separa as redes `application_net`, `database_net`, `wazuh_net` e `monitoring_net`. A `database_net` é `internal`, sem rota de saída, e o backend é o único serviço que participa ao mesmo tempo da rede de aplicação e da de banco.

### Orquestração

A VM interna roda **Docker Swarm** (um nó) com três stacks separadas, cada uma com o seu arquivo:

| Stack | Arquivo | Serviços |
|---|---|---|
| aplicação | `docker-stack.interna.yml` | backend e PostgreSQL |
| SIEM | `docker-stack.wazuh.yml` | Wazuh indexer, manager e dashboard |
| cofre | `docker-stack.cofre.yml` | OpenBao |

Usar Swarm em vez de Compose na interna trouxe três coisas:

- **Secrets do Swarm** (`external: true`): as senhas e os certificados são criados uma vez no cluster e entregues em `/run/secrets` só para o serviço que precisa deles. Não ficam em arquivo no servidor nem aparecem em `docker service inspect`.
- **Redes overlay isoladas** por stack, e a de banco marcada como `internal`, sem saída.
- **`restart_policy`**: se um container cai, ou se a resposta ativa mata um container comprometido, o Swarm sobe outro limpo a partir da imagem.

A DMZ roda Docker Compose, já que tem só o WAF.

## Controles por camada

### Acesso administrativo (ZTNA)

O acesso de administração às VMs (SSH, Wazuh, cofre e pfSense) é feito pelo **Twingate**, com um conector em cada VM. A identidade vem de login social (GitHub) com MFA, e cada recurso só aparece pra quem está no grupo certo.

| Recurso | Destino | Política |
|---|---|---|
| ssh-dmz | 192.168.9.34:22 | `zt-admin`: MFA, reautenticação a cada 8 h |
| ssh-interna | 192.168.9.50:22 | `zt-admin` |
| wazuh.lustre | 192.168.9.50:443 | `zt-admin` |
| cofre.lustre | 192.168.9.50:8200 | `zt-critico`: MFA, reautenticação a cada 1 h |
| pfsense.lustre | 192.168.9.16:443 | `zt-critico` |

O console de administração do próprio Twingate também exige MFA, com reautenticação a cada 1 h.

### Borda

- WAF com **ModSecurity + OWASP Core Rule Set** na frente de tudo. SQLi, XSS e path traversal recebem 403, e o bloqueio gera alerta no Wazuh.
- Rate limit no Nginx para o login e para a verificação do MFA (429 quando estoura), allowlist do cabeçalho `Host` e HSTS.
- **Fail2ban** (nftables) lendo o log do WAF e banindo IPs que insistem.

### Transporte

- **mTLS do WAF pro backend**, com certificado de cliente emitido por uma CA interna (EC P-256). Uma conexão sem certificado é recusada e gera alerta.
- **TLS 1.3 com `verify-full` do backend pro PostgreSQL.** O `pg_hba` só aceita `hostssl`, e a aplicação usa um papel de banco restrito, separado do dono do schema.

### Aplicação

- **RBAC** com 4 papéis em grupos do Django: `cliente`, `parceiro`, `administrador` e `tester`. Ninguém se promove pelo cadastro: papel privilegiado só por concessão de um administrador.
- **MFA TOTP obrigatório** no login (django-otp), inclusive no Django Admin.
- **Autorização por objeto.** Um cliente não acessa carrinho nem pedido de outro, e um parceiro só enxerga os produtos e itens de pedido da própria loja. Tentativas respondem 404 e viram evento de segurança.
- **Throttling de login** pelo IP real do cliente (o último item do `X-Forwarded-For` que o WAF anexa).
- **Logs de segurança em JSON** (falha de login, MFA inválido, acesso a objeto alheio, rota privilegiada negada, ações no admin), coletados pelo Wazuh.

### Segredos

- Nada de segredo no repositório. Os segredos chegam aos containers como **Docker Secrets** versionados.
- A origem é um cofre **OpenBao 2.7.1**: unseal Shamir (3 partes, 2 para abrir), login userpass com política `admin`, tokens de 8 h e log de auditoria enviado ao Wazuh.

### Containers

Nenhum container roda privilegiado ou monta o `docker.sock`.

## Detecção e resposta

### Wazuh 4.14.7

Manager, indexer e dashboard ficam na VM interna, com agentes no host das duas VMs. A comunicação interna do Wazuh também é TLS com verificação completa, usando uma CA separada da CA da aplicação. Escrevi regras e decoders próprios para cada fonte:

| Fonte | Regras | O que detecta |
|---|---|---|
| Backend Django | 1001xx | falha de login, força bruta por origem, MFA inválido repetido, throttling, IDOR e enumeração, rota privilegiada negada, conexão recusada pelo mTLS |
| PostgreSQL | 10013x | conexão sem TLS recusada pelo `pg_hba`, falha de senha, força bruta |
| Falco | 1002xx | shell em container, acesso ao `docker.sock`, secret lido, evasão, conexão de saída, mapeados no MITRE ATT&CK |
| WAF | 1003xx | bloqueio do ModSecurity, rajada de bloqueios, `limit_req`, 502 do backend |
| Fail2ban | 1004xx | ban, unban e reincidência |
| Twingate | 1007xx | eventos de acesso administrativo |
| Saúde dos agentes | 1008xx | agente ou sensor sem enviar eventos |

### Falco e resposta ativa

O Falco roda no host da VM interna, com regras próprias em `infra/falco/rules.d/`. Alguns alertas disparam resposta automática pelo Wazuh:

| Alerta | Resposta |
|---|---|
| shell em container, `docker.sock`, container privilegiado, secret lido, ferramenta de rede | pausa o container, guarda evidências (inspect, top, diff e logs) e recria o container a partir da imagem, descartando o que o atacante deixou |
| conexão de saída para IP público | bloqueia o IP de destino na chain `DOCKER-USER` por 1 h |
| tentativa de parar um sensor | religa o Falco e o Fail2ban |
| Falco sem eventos há 1 h | reinicia o Falco, no máximo uma vez por hora |

## Pentest e correções

O ambiente foi atacado a partir de uma máquina Kali (192.168.111.9). Estes controles funcionaram já no pentest:

- WAF bloqueando SQLi e XSS com 403 (alerta 100301)
- mTLS recusando conexão direta ao backend (alerta 100120)
- Falco detectando shell em container (alerta 100210)
- Fail2ban, hardening dos containers, PostgreSQL segmentado com TLS `verify-full`, RBAC e MFA

Duas lacunas de **detecção** apareceram no pentest autenticado, e eu corrigi e validei as duas ao vivo:

- **VULN-06, força bruta sem evento.** Requisições de login malformadas (HTTP 400) e falhas no login do admin não geravam evento, então nem o Wazuh nem o Fail2ban reagiam. O Django passou a registrar `login_failed` em todos esses casos, e ganhou regras e jail correspondentes.
- **VULN-07, abuso autenticado invisível.** Um usuário logado testando IDs de outros pedidos ou entrando em rotas de parceiro não deixava rastro. Agora a aplicação gera `object_not_found` e `privileged_route_denied`, e o Wazuh alerta na tentativa isolada e na sequência (enumeração).

## Testes de segurança

- **115 testes** no backend (pytest), cobrindo autenticação, MFA, papéis, isolamento entre lojas e entre clientes.
- **Semgrep (SAST).** Encontrou o Nginx repassando o cabeçalho `Host` do cliente direto pro backend, o que permitiria forjar o host. Corrigi com uma allowlist no Nginx, e a varredura ficou em 0 achados.
- **OWASP ZAP (DAST)**, com varredura anônima e autenticada. Os relatórios estão em [`security/zap/`](security/zap/).

## Conta de avaliação

O comando `seed_test_user` cria a conta `teste@pucparana.com`, com senha fixa e sem MFA, para a avaliação do trabalho. Ela tem o papel `tester`, que tem as mesmas permissões de cliente. Mesmo se alguém colocar essa conta num grupo privilegiado ou marcar `is_staff` no banco, o código continua tratando ela como cliente, e o Admin recusa salvar essa combinação. A isenção de MFA vem da variável `MFA_EXEMPT_USERS`. Fora da avaliação, o certo é subir com ela vazia e não rodar o seed.

## Rodando

Desenvolvimento (Vite com hot-reload):

```bash
cp .env.example .env
./infra/scripts/init-secrets.sh     # gera os segredos locais em secrets/
docker compose up --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py seed_catalog
```

A loja fica em <http://127.0.0.1:5173>. Contas de staff precisam configurar o TOTP no primeiro acesso.

Perfil de produção local (WAF, Gunicorn e TLS nos saltos internos):

```bash
./infra/scripts/generate-internal-pki.sh
docker compose -f docker-compose.prod.yml up --build
```

Fica em <https://127.0.0.1:8443>, com certificado autoassinado.

Testes:

```bash
docker compose run --rm backend pytest
```
