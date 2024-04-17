# Princípios de Projeto utilizados
* Inversão de dependências
* Lei de Demeter
* Segregação de Interfaces

# Inversão de dependências
 O padrão Factory, por exemplo, inverte a dependência de hambúrguer em relação à classe concreta, permitindo trabalhe com uma interface em vez de uma implementação concreta.

```java
package Factory;
public interface Hamburguer {
    public void preparar();
    public double getPreco();
    public void setPreco(double preco);
}
```

# Lei de Demeter
 O padrão Fachada segue a Lei de Demeter, pois fornece uma interface simplificada para um subsistema complexo, permitindo que os Clientes interajam apenas com a fachada em vez de lidar diretamente com os componentes internos.

```java
public class Main {
    public static void main(String[] args)  throws ClassNotFoundException{
    
        Strategy s = new StategyCartao();
        Fachada fachada = new Fachada(s);

        Cliente cliente1 = new Cliente(1, "Cliente 1", 20.0);

        List<Integer> pedidosCliente1 = new ArrayList<>();
        pedidosCliente1.add(1);
        pedidosCliente1.add(2);
        List<Integer> adicionaisCliente1 = new ArrayList<>();
        adicionaisCliente1.add(1);
        adicionaisCliente1.add(2); 
        cliente1.setPedidos(pedidosCliente1);
        ...
        }
 }
```

# Segregação de Interfaces
O padrão Observer separa a interface do sujeito observado da interface dos observadores, permitindo que esses últimos sejam adicionados ou removidos sem afetar o sujeito.

```java
package Observer;
import Strategy.Strategy;

public class Garcom implements Obs{
    public void update(Strategy s, double t){
        System.out.println("Pedido pronto!");
        s.formaDePagamento(t);
    }
}
```