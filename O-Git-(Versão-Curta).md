By Dayanne Fernandes 

Após instalar o git hub no seu computador, sendo windows ou linux, tanto faz, você vai abrir seu shell e digitar os seguintes comandos dentro da pasta onde foi instalado o git (caso não tenha sido instalado uma pasta então crie alguma para guardar seus projetos futuros do git):

git clone https://github.com/Dayof/bomberman
- Clona o repositório que eu copiei do original

git branch
- Confere a lista de branchs atuais do projeto clonado

git branch <nome>
- Cria um novo branch, sendo que <nome> será substituído por um nome qualquer que você prefira

git checkout <nome>
- Muda para o branch que você acabou de criar

Então está criada sua branch, mas para ela aparecer no projeto você precisa comitar algo, então crie alguma coisa e faça os seguintes procedimentos:

git add .
- Adiciona arquivos que você criou ou modificou recentemente

git commit -m "Arquivo modificado por isso e aquilo"
- git commit serve para você comitar todos arquivos que você adicionou, e o comando -m serve para você colocar um comentário com aspas logo após, é bastante recomendado que você comente SEMPRE seus commits, porque eles vão para um histórico e seria ótimo saber porque você alterou algo.

git push origin <nome>
- Envia as alterações feitas para seu branch

git status
- Checa o status do seu branch e confira se você não alterou nada mais e esqueceu de comitar

Fim, você clonou o repositório e criou sua branch e ainda já fez um commit inicial. Claro que isso tudo é no shell, caso você tenha instalado o git no windows tem uma interface lindona para fazer tudo isso com apenas alguns clicks, e nem precisa clonar pelo shell, pode clonar diretamente no site e ela vai abrir na sua interface diretamente e lá terá opções para você criar sua branch e realizar commits de algum arquivo alterado ou criado, e ainda sincronizar com sua branch recém criada, que seria todos estes passos que citei acima.

É isso, não sei se vai dar certo para todo mundo, mas caso tenha algum problema comente abaixo e eu tento ajudar, caso contrário entre nesse oráculo dos programadores que com certeza sua dúvida estará por lá, respondida e explicada ~~ 
