*OPCIONAL*: Fica melhor para transferir arquivos diretamente da/para a constantine

-  `ssh -f ls17@macalan.c3sl.ufpr.br -L 2222:constantine:22 -N`
-  `ssh -p 2222 ls17@localhost` para abrir uma sessão ssh
-  `rsync -progress -azvhe 'ssh -p 2222' /src ls17@localhost:/dst` para transferir arquivos

Lembrar de abrir um túnel/porta por sessão/transferência simultânea