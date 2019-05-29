# Ambiente Virtual
Vulgo _virtualenv_. Aqui você vai manter seu código Python em um ambiente **organizado** e livre de interferências. Para que você não use seu diretório padrão (C:\User\seunome), iremos criar um diretório. 
P.S: mas você pode usar seu diretório padrão também. Seu computador, suas regras.

## Novo diretório
Abra o **promp** e digite: 
> `mkdir novorepositorio`

Depois entre nesse repositório.
> `cd novorepositorio`

## Criando o Ambiente Virtual (virtualenv)
Para criar o ambiente basta digitar:

> `C:\Users\User\novorepositorio> python -m venv myvenv`

(esse myvenv poderia ser qualquer nome)

### Antes de instalar o Django ...
Agora você vai usar o comando a seguir para atualizar o `pip` (utilizado para instalar o Django).

> `C:\Users\User\novorepositorio> python -m pip install --upgrade pip`

Em seguida você vai abrir lá na sua pasta de usuário, fora do promp pra facilitar, e abre a pasta que tem o nome do repositório que você acabou de criar. Repare que dentro dela tem uma pasta chamada de myvenv que você criou nos primeiros passos. Então, dentro dessa pasta com nome do repositório você vai colocar um arquivo .text com o nome requerments.

> requeriments.txt`

dentro desse arquivo você irá digitar:

> Django~=2.0.6

## Instalando o Django
Agora você volta no `promp` e executa o comando que chama esse `.txt` para instalação do Django:

> `pip install -r requirements.txt`

E fim. O Django estará instalado. Para verificar a versão (e se deu tudo certo mesmo né) você pode digitar no `promp`:

> `python`

> `import django`

> `django.get_version()`

Para sair desse ambiente "python" basta digitar:

> `exit()`