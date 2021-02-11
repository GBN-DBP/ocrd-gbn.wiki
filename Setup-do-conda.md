O Anaconda pode ser utilizado para gerenciar ambientes virtuais que possibilitam atividades interessantes como a instalação de dependências sem a necessidade de ter permissão de administrador, a seleção da versão do python utilizada, o isolamento das dependências do projeto (evitando conflitos), etc.

-  `wget https://repo.anaconda.com/archive/Anaconda3-2020.02-Linux-x86_64.sh` baixa o instalador do Anaconda
-  `bash Anaconda3-2020.02-Linux-x86_64.sh` executa o instalador, dando início à instalação interativa
-  É interessante permitir que o comando `conda init` seja executado no startup, assim o conda iniciará automaticamente quando uma sessão ssh for aberta
-  Reinice a sessão, conforme orientado na instalação
-  `conda create -n ocrd python=3.6.9 anaconda` cria um ambiente virtual chamado `ocrd` com python 3.6.9
-  `conda activate ocrd` ativa o env `ocrd`. Todo pacote conda ou pip (python) instalado enquanto o env estiver ativado será instalado dentro dele, portanto para acessá-los novamente em outra sessão é sempre necessário ativar o ambiente.