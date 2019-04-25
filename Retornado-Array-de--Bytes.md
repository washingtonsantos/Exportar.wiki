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
        var exportar = new Exportar.XLSX();
        var array = exportar.GerarArquivo(pessoas);        
     } 
    }


> _Obs: É possível obter retorno de array de byte[] em todos os métodos_