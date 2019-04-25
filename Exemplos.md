**Uso Básico**
**Exemplo 1**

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
        //após adicionar use o namespace abaixo

        new Exportar.XLSX().GerarArquivo(pessoas);
        
     }  
   }