# Kom Doodba 18

Configuração de ambiente Odoo 18 para o projeto Kom, com Docker Compose e Doodba.
O projeto reúne serviços Docker, dependências do Odoo e tarefas para operar o
ambiente de desenvolvimento.

## Desenvolvimento local

Instale Docker com Compose e Python com Invoke. Confira em
[repos.yaml](odoo/custom/src/repos.yaml) os repositórios necessários e eventuais
permissões de acesso.

```bash
invoke develop
invoke img-pull
invoke git-aggregate
invoke img-build
invoke start
```

A instância de desenvolvimento usa por padrão `http://localhost:18069`.
Consulte `invoke --list` para ver as tarefas para preparar o banco e acompanhar
os serviços. O arquivo [setup-devel.yaml](setup-devel.yaml) documenta também a
agregação via Docker Compose.

## Configuração

- [devel.yaml](devel.yaml) define serviços, portas e volumes locais.
- [addons.yaml](odoo/custom/src/addons.yaml) seleciona os addons agregados.
- [tasks.py](tasks.py) define as tarefas Invoke.

Projeto mantido por Kom. [Licença](LICENSE) · [Documentação do Doodba](https://github.com/Tecnativa/doodba)
