Seja `user` o seu login na rede do DINF.

- `ssh -f user@macalan.c3sl.ufpr.br -L 2222:constantine:22 -N` cria um túnel para a constantine através da macalan. Desta forma, tudo o que for enviado para a porta 2222 da máquina local será redirecionado para a macalan e de lá para a porta 22 (ssh) da constantine.
- `ssh -p 2222 user@localhost` abre uma sessão ssh na constantine através do túnel
- `rsync -progress -azvhe 'ssh -p 2222' /src user@localhost:/dst` transfere um arquivo `/src` da máquina local para `/dst` da constatine
- `rsync -progress -azvhe 'ssh -p 2222' user@localhost:/src /dst` transfere um arquivo `/src` da constatine para `/dst` da máquina local

Observações:

- Apenas uma conexão pode estar aberta simultaneamente, então se há uma sessão ssh aberta, por exemplo, é necessário abrir outro túnel, utilizando outra porta, para iniciar uma segunda sessão ou transferir arquivos por rsync.
- Para se autenticar na constantine por chave ssh, copie a chave pública da máquina local (`~/.ssh/id_rsa.pub`) para o arquivo `~/.ssh/known_hosts` da constantine