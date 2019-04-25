**Uso Básico**

    public class Pessoa
    {
     public int Id { get; set; }
     public string Nome { get; set; }
    }

    public class Program 
    {

       static void Main(string[] args)
       {
         Pessoa pessoa = new Pessoa();
         pessoa.Id = 1;
         pessoa.Nome = "Washington Silva Santos";

         List<Pessoa> pessoas = new List<Pessoa>();
         pessoas.Add(pessoa);

         //crie o objeto acessando o Método Público Gerar Arquivo
         new Exportar.XLSX().GerarArquivo(pessoas); 
                     
      } 
 
    }
***
**Outros Exemplos verifique em:**
[Overloads](https://github.com/washingtonsantos/Exportar/wiki/OVERLOADS)
 