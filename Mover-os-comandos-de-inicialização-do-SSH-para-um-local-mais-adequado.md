# Mover os comandos de inicialização do SSH para um local mais adequado

Crie o arquivo `~/.ssh/agent-startup` (caso não exista):

```sh
touch ~/.ssh/agent-startup
```

Adicione os comandos de inicialização do SSH ao arquivo (abra no editor e adicione as linhas abaixo):

```sh
# Inicia o ssh-agent se não estiver rodando
if ! pgrep -u "$USER" ssh-agent > /dev/null; then
  eval "$(ssh-agent -s)" > /dev/null
fi

# Adiciona a chave apenas se ainda não estiver carregada
ssh-add -l | grep -q "id_github" || ssh-add ~/.ssh/id_github > /dev/null 2>&1
```

Modifique o ~/.zshrc para chamar esse script de forma silenciosa. Adicione esta linha ao final do arquivo:

```sh
[[ -f ~/.ssh/agent-startup ]] && source ~/.ssh/agent-startup
```

Recarregue o zshrc:

```sh
source ~/.zshrc
```

Isso vai garantir que o ssh-agent seja iniciado corretamente, mas sem gerar saída no terminal, evitando o aviso do Powerlevel10k.