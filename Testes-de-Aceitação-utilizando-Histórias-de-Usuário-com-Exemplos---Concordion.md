# Let's Start
**Passo 1 - Criando o projeto no Eclipse**
* No Eclipse, baixe o master do Projeto e crie um branch chamado: **ConcordionEx002**.
> Como criar o projeto no Eclipse?
> Clique com o botão direito no **Project Explorer**, no menu de contexto clique em **Import**, escolha a opção **Project from Git** e clique em **Next**. Na sequência, escolha a opção **Clone URI**.No campo **URI** informe: https://github.com/ernanics/bankapp-concordion.git. Clique em **Next**, **Next**, **Next**.
>
> Feito o clone do repositório, selecione a opção **Import using the New Project wizard** e clique em **Finish**
>
> No **Project Wizard** selecione a opção **Java Project** e clique em **Next**.
>
> Desmarque a opção **Use default location** e preencha o campo **Location** com o caminho onde o Eclipse fez o clone do projeto Git, por exemplo: C:\Users\username\git\bankapp-concordion automaticamente o campo **Project name** será preenchido com bankapp-bankapp-concordion. Clique em **Finish**
>
> No **Project Explorer**, clique com o botão direito sobre o projeto. No menu de contexto clique em: **Build Path** -> **Configure Build Path**. Verifique se a Library JUnit está adicionado ao projeto, se não estiver: Clique em **Add Library**, selecione **JUnit**, clique em **Next** e selecione **JUnit4**. Verifique também se todos os **jars** da pasta **dependencies** do projeto também estão no build path. Para isso, clique em **Add JARSs...**, abra a pasta **dependencies** do projeto **bankapp-concordion** e verifique que todos os jars já estão no build path.
>
> Finalizada a configuração, faça um **clean** no projeto (**Project**-> **Clean**).
>
> Agora clique com o botão direito sobre o projeto. No menu de contexto acione: **Team**->**Switch To**->**New Branch...**
>
> Preencha o campo **Branch name** com **ConcordionEx002** e clique em **Finish**
>
> Pronto! O Projeto está configurado e você está trabalhando no seu próprio branch.

**Passo 2 - Execução de Testes**
* Dentro de **src/test/java** procure o package **br.ufsc.concordion.fixtures**, clique com o botão direito sobre os arquivo **EMICalculatorFixture.java** e e selecione a opção  **Run As**->**JUnit**. Faça o mesmo com o arquivo **WithdrawFixture.java**. Quando você executar este arquivo, uma mensagem como está será emitida no console:
Exceptions occurred in the 'before' example in 'file://C:\Users\username\AppData\Local\Temp\concordion\br\ufsc\concordion\fixtures\EMICalculator.html'. See the output specification for details.

file://C:\Users\username\AppData\Local\Temp\concordion\br\ufsc\concordion\fixtures\EMICalculator.html
Successes: 0, Failures: 0

Abra em um navegador o outputfile para ver o resultado do teste.

**Passo 3 - Codificação do Glue Code**
* Quando você executou os testes no Passo 2, o sistema retornou um erro de que os métodos do código de cola não estavam codificado. Então, implemente o glue code e execute os testes novamente. Faça ajustes até que todos os testes sejam executados com sucesso. Exemplos podem ser encontrados no branch "ConcordionEx001".

Mais informações em: https://concordion.org/tutorial/java/html/