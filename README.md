ALUNO
import java.time.LocalTime;

public class Aluno {

    String nome;
    int idade;
    String datadenascimento;
    String telefone;
    String nomedoresponsavel;

    // Construtor correto
    public Aluno(String nome, int idade, String datadenascimento, String telefone, String nomedoresponsavel){
        this.nome = nome;
        this.idade = idade;
        this.datadenascimento = datadenascimento;
        this.telefone = telefone;
        this.nomedoresponsavel = nomedoresponsavel;
    }

    public void apresentar () {
        System.out.println("nome: " + nome);
        System.out.println("idade: " + idade);
        System.out.println("datadenascimento: " + datadenascimento);
        System.out.println("telefone: " + telefone);
        System.out.println("responsável: " + nomedoresponsavel);
    }

    public void saudacao(){
        int hora = LocalTime.now().getHour();

        if (hora >= 5 && hora < 12){
            System.out.println("Bom dia!");
        } else if (hora >= 12 && hora < 18){
            System.out.println("Boa tarde!");
        } else {
            System.out.println("Boa noite!");
        }
    }

    public static void main(String[] args){
        Aluno a1 = new Aluno("Leticia", 16, "13/06/2009", "99999-9999", "marcia");

        a1.saudacao();
        a1.apresentar();
    }
