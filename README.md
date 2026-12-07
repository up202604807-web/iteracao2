import java.io.FileNotFoundException;
import java.util.Scanner;
public class Main {
    static Scanner ler = new Scanner(System.in);
    public static void main(String[] args) throws FileNotFoundException {
        final int MAXESTUDANTES = 100;
        int[] numEst = new int[MAXESTUDANTES];
        int[] ectsInsc = new int[MAXESTUDANTES];
        int[] ectsConc = new int[MAXESTUDANTES];
        int[] projAtrib = new int[MAXESTUDANTES];
        int[] prefObtida = new int[MAXESTUDANTES];
        String[] nomeEst = new String[MAXESTUDANTES];
        double[] mediaEst = new double[MAXESTUDANTES];
        double[] pontEst = new double[MAXESTUDANTES];
        int nEst = 0;
        int[] codProj = new int[MAXESTUDANTES];
        int[] ramoProj = new int[MAXESTUDANTES];
        int[] vagasTot = new int[MAXESTUDANTES];
        int[] vagasOcup = new int[MAXESTUDANTES];
        String[] descProj = new String[MAXESTUDANTES];
        int nProj = 0;
        int[][] prefs = new int[MAXESTUDANTES][5];
        int opcao;
        boolean carregado= false;
        do {
            menu();
            opcao = ler.nextInt();
            if (opcao == 1) {
                interpretarOpcao(opcao);
                carregado = true;
            } else if (opcao >= 2 && opcao <= 10) {
                if (!carregado) {
                    System.out.println("Precisa de carregar os dados nos ficheiros. Seleciona a opção 1 do menu.");
                } else {
                    interpretarOpcao(opcao);
                }
            }
        }while (opcao != 0) ;
        }
    public static void menu() {
        System.out.print("----------ATRIBUIÇÃO DE PROJETOS DE ESTÁGIO ----------\n" +
                "1 -Carregar dados dos ficheiros\n" +
                "2 - Listar estudantes por pontuação\n" +
                "3 - Listar projetos\n" +
                "4 - Listar projetos por procura\n" +
                "5 -Executar atribuiçãode projetos\n" +
                "6 -Consultar estudantes colocados\n" +
                "7 -Consultar estudantes não colocados\n" +
                "8 -Consultar projetos com vagas disponíveis\n" +
                "9 -Apresentar estatísticas\n" +
                "10 -Guardar resultados em ficheiros\n" +
                "0 -Sair\n" +
                "Digite a opção do menu:");
    }
    public static void interpretarOpcao(int opcao) {
        switch (opcao) {
            case 1:
                break;
            case 2:
                break;
            case 3:
                break;
            case 4:
                break;
            case 5:
                break;
            case 6:
                break;
            case 7:
                break;
            case 8:
                break;
            case 9:
                break;
            case 10:
                break;
            case 0:
                System.out.print("A sair.");
                break;
            default:
                System.out.print("Numero da opção errada.");
                break;
        }
    }
    public static int verificarInt(int num) {
        while (num < 0) {
            System.out.print("Número inválido. Digite novamente:");
            num = ler.nextInt();
        }
        return num;
    }
    public static int procurarElem(int valor, int[] v, int numeroElem) {
        boolean encontrou = false;
        int i = 0;
        while (i < numeroElem && !encontrou) {
            if (v[i] == valor) {
                encontrou = true;
            } else {
                i++;
            }
        }
        if (encontrou) {
            return i;
        } else {
            return -1;
        }
    }
    public static float[] calcEficacia (int[]ectsInsc, int[]ectsConc) {
        float[]eficacia = new float [5];
        for (int i = 0; i < 5 ; i++) {
            eficacia[i] = (float) ectsConc [i] / ectsInsc[i];
        }
        return eficacia;
    }
    public static float[] calcPA (float[]media, float[]eficacia) {
        float[]pontAcademica = new float [5];
        for (int i = 0; i < 5; i++) {
            pontAcademica[i] = (float) media[i] * eficacia[i];
        }
        return eficacia;
    }
}
