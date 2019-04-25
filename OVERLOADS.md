**Overload**

**MÉTODOS**

**`public byte[] GerarArquivo<T>(List<T> listaGenerica)`**
>exportar excel a partir de uma lista genérica

>         Parâmetros
>
>         param name="listaGenerica"
***
**`public byte[] GerarArquivo<T>(List<T> listaGenerica, string caminhoParaSalvarArquivo)`**
>exportar excel a partir de uma lista genérica, necessita caminho válido com extensão '.xlsx'` 
>
>         Parâmetros
>
>         param name="listaGenerica"
>         param name="caminhoParaSalvarArquivo" 
***
**`public byte[] GerarArquivo<T>(List<T> listaGenerica,  string caminhoParaSalvarArquivo, string nomeDaPlanilha)`**
>exportar excel a partir de uma lista genérica, necessita caminho válido com extensão '.xlsx',informe o nome da planilha.` 

>         Parâmetros
>
>         param name="listaGenerica"
>         param name="caminhoParaSalvarArquivo"
>         param name="nomeDaPlanilha"
***
**`public byte[] GerarArquivo<T>(List<T> listaGenerica, string caminhoParaSalvarArquivo, string nomeDaPlanilha, string backgroundCabecalho = "Red", string foregroundCabecalho = "White")`**
>exportar excel a partir de uma lista genérica, informe o nome da planilha, necessita caminho válido com extensão '.xlsx', >informe a cor do background do cabeçalho (cor deve ser informada no idioma EN ex.: 'RED'),informe o foreground (cor deve >ser informada no idioma EN ex.: 'WHITE').  ` 

>         Parâmetros
>
>         param name="listaGenerica"
>         param name="caminhoParaSalvarArquivo"
>         param name="nomeDaPlanilha"
>         param name="backgroundCabecalho"
>         param name="foregroundCabecalho"
