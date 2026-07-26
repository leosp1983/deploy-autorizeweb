# deploy-autorizeweb

## Objetivo

Faz o deploy de uma nova versão do artefato AutorizeWeb em um cluster Jboss, um servidor por vez (`serial: 1`), com validação do serviço ao final.

## Como funciona

O playbook (`autweb.yml`) roda em sequência:

1. Cria o diretório temporário de deploy (role `folder`).
2. Baixa e descompacta o artefato (role `download`).
3. Para o Jboss, substitui o diretório de deployments pelo artefato novo e reinicia o serviço (role `deploy`).
4. Aguarda a porta 8080 responder e valida o endpoint de monitoramento de conexões (role `status`).

## Requisitos

- Acesso SSH ao servidor com o Jboss.
- Um arquivo `group_vars/all` local, criptografado com `ansible-vault`, com as variáveis reais (veja `group_vars/all.example.yml`).

## Uso

```bash
ansible-playbook autweb.yml \
  --vault-password-file .vault_pass \
  -e ambiente=nome-do-grupo \
  -e url_artefatos=https://.../artefato.tgz
```

## Variáveis

- `ambiente`: grupo de inventory dos servidores de destino.
- `url_artefatos`: URL do artefato `.tgz` a ser baixado.
- `temp_dir` / `backup_dir` / `jboss_dir`: diretórios usados no processo de deploy (vault, `group_vars/all`).
- `jenkins_pw`: senha de acesso ao Jenkins, hoje não utilizada no código ativo (autenticação comentada na role `download`) — vault, `group_vars/all`.

## Segurança

O projeto original guardava as variáveis, incluindo a senha do Jenkins, em `group_vars/all` **em texto puro, sem nenhuma criptografia**. Esse arquivo foi removido do controle de versão e substituído por `group_vars/all.example.yml`, com valores fictícios. Ao configurar este projeto, crie o `group_vars/all` local e criptografe com `ansible-vault` antes de usar. O domínio interno e o path da aplicação foram substituídos por valores genéricos.
