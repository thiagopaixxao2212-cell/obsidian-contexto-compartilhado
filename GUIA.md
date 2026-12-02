# Guia de configuração e validação

## Trabalhar no mesmo cofre

- **Obsidian:** abra a pasta raiz como cofre e localize **00 - Central → Contexto Compartilhado**.
- **Codex:** escolha a pasta raiz como projeto local, para que as novas sessões carreguem as instruções em `AGENTS.md`.
- **Claude Code:** abra uma nova sessão nessa mesma pasta. Na raiz, `CLAUDE.md` indica onde retomar. Em outra modalidade do Claude, confirme que a sessão tem acesso local à pasta e peça explicitamente a leitura da nota.

Cada assistente consulta as notas gravadas quando recebe a tarefa. As ferramentas podem exigir autorização para acessar a pasta ou editar arquivos. [Projetos locais com o Codex](https://learn.chatgpt.com/docs/projects#use-local-projects-for-folders-and-codebases) · [Como o Claude Code carrega instruções](https://code.claude.com/docs/en/memory).

## Teste de passagem entre assistentes

1. Comece uma sessão nova em cada ferramenta com a mesma pasta.
2. Sem colar o conteúdo da nota, peça que cada assistente indique a decisão e o próximo passo do **Contexto Compartilhado**. A resposta esperada é **usar um cartão de três passos** e **testá-lo com dois leitores fictícios**.
3. Na sua cópia de teste, peça a um assistente que altere o próximo passo para uma frase inédita e salve a nota. Abra outra sessão no segundo assistente. Ele deve recuperar essa frase pela leitura do arquivo.
4. Reponha o exemplo original, se quiser deixar a cópia pronta para outra demonstração.

## Sincronização manual opcional com GitHub

Para sincronizar notas de trabalho, crie um repositório **privado** no GitHub e use-o como destino da sua cópia. Abra a pasta desse repositório como cofre. Se a cópia veio de um clone deste exemplo, confirme com `git remote -v` para onde o Git envia antes de qualquer push.

Se o clone ainda aponta para o exemplo público, crie um repositório privado vazio e configure o novo destino. Substitua o endereço abaixo pelo do seu repositório:

~~~sh
git remote rename origin exemplo-publico
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git remote -v
git push -u origin main
~~~

Na pasta da sua cópia:

~~~sh
git pull --ff-only
git status --short
git diff
git add -- "00 - Central/Contexto Compartilhado.md"
git diff --cached
git commit -m "Atualiza o contexto compartilhado"
git push
~~~

O primeiro `pull` pressupõe que a cópia já acompanha uma branch no GitHub. Se houver divergência entre as versões, revise as alterações antes de continuar.

Para fazer isso dentro do Obsidian, instale **Git** pelo catálogo de plugins comunitários, somente em um cofre onde você confia na extensão. Comece com sincronização automática desligada. Abra **Git: Open source control view**, revise o que mudou, prepare apenas as notas que quer enviar e use **Commit staged** e **Push**. [Instalação oficial do plugin Git](https://publish.obsidian.md/git-doc/Installation) · [Comandos do plugin](https://publish.obsidian.md/git-doc/Features).

A pasta de exemplo inclui exclusões comuns no `.gitignore`. Revise também o texto dentro das notas antes de enviar. Mantenha credenciais e dados confidenciais fora do cofre sincronizado.
