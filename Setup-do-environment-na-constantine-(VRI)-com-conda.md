Túnel ssh host->constantine através da macalan
=============================

*OPCIONAL*: Fica melhor para transferir arquivos diretamente da/para a constantine

-  `ssh -f ls17@macalan.c3sl.ufpr.br -L 2222:constantine:22 -N`
-  `ssh -p 2222 ls17@localhost` para abrir uma sessão ssh
-  `rsync -progress -azvhe 'ssh -p 2222' /src ls17@localhost:/dst` para transferir arquivos

Lembrar de abrir um túnel/porta por sessão/transferência simultânea

Instalação e setup do conda
=================

-  `wget https://repo.anaconda.com/archive/Anaconda3-2020.02-Linux-x86_64.sh`
-  `bash Anaconda3-2020.02-Linux-x86_64.sh`
-  Prossiga com instalação interativa, permita que rode `conda init` no startup
-  Reinice a sessão, conforme orientado na instalação
-  `conda create -n ocrd python=3.6.9 anaconda` para criar o env
-  `conda activate ocrd` para ativar o env