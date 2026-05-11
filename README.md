# 🔍Pesquisa: Como conectar 3 linguagens a um banco de dados

Este documento apresenta métodos de conexão ao MySQL em diferentes linguagens, complementando o estudo de PHP.


![Gráfico de Barras - Médias por Marca](imagem/img.png)

## PHP
*(Conteúdo visto em aula)*

---

## Python

Em Python, uma das bibliotecas mais utilizadas é a `mysql-connector-python`.

**Instalação:**
```bash
pip install mysql-connector-python
```

**Exemplo de Código:**
```python
import mysql.connector

try:
    # Estabelecendo a conexão
    conexao = mysql.connector.connect(
        host="localhost",
        user="root",
        password="sua_senha",
        database="nome_do_banco"
    )

    if conexao.is_connected():
        print("Conectado com sucesso!")

except mysql.connector.Error as erro:
    print(f"Erro ao conectar: {erro}")
finally:
    if 'conexao' in locals() and conexao.is_connected():
        conexao.close()
```

**Explicação:**
O método `connect()` cria o objeto de conexão. O cursor (não mostrado no trecho simples) é o que permite executar comandos SQL e recuperar resultados via `execute()` e `fetchall()`. [1, 2, 3].

---

## JavaScript (Node.js)

No ambiente Node.js, utiliza-se comumente o pacote `mysql` ou `mysql2`.

**Instalação:**
```bash
npm install mysql
```

**Exemplo de Código:**
```javascript
const mysql = require('mysql');

const conexao = mysql.createConnection({
  host: "localhost",
  user: "seu_usuario",
  password: "sua_senha",
  database: "nome_do_banco"
});

conexao.connect(function(err) {
  if (err) {
    console.error('Erro na conexão: ' + err.stack);
    return;
  }
  console.log('Conectado como id ' + conexao.threadId);
});
```

**Explicação:**
O `require('mysql')` carrega o driver. O método `createConnection` define os parâmetros, e `connect` efetivamente abre o canal de comunicação com o servidor.

---

## Java

Em Java, a conexão é feita através do **JDBC** (Java Database Connectivity). [1]

> **Nota:** É importante lembrar que é necessário o arquivo `.jar` do MySQL Connector/J.

**Exemplo de Código:**
```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class ConectaBanco {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/nome_do_banco";
        String usuario = "root";
        String senha = "sua_senha";

        try {
            Connection conexao = DriverManager.getConnection(url, usuario, senha);
            System.out.println("Conexão estabelecida!");
            conexao.close();
        } catch (SQLException e) {
            System.out.println("Erro na conexão: " + e.getMessage());
        }
    }
}
```

**Explicação:**
O `DriverManager` gerencia os drivers instalados. A URL de conexão segue o padrão `jdbc:mysql://[host]:[porta]/[banco]`. O tratamento com `try-catch` é obrigatório para lidar com falhas de rede ou credenciais incorretas.

