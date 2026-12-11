import java.io.File;
import java.io.FileNotFoundException;
import java.util.Formatter;
import java.util.Scanner;
public class Main {
    static Scanner ler = new Scanner(System.in);
    public static final int MAXESTUDANTES = 100;
    public static final int MAXPROJETOS = 100;
    public static final int MAXPREFS = 5;
    public static final String PATH = "ficheiros/";
    public static final String FESTUDANTES = "estudantes.txt";
    public static final String FPREFERENCIAS = "preferencias.txt";
    public static final String FPROJETOS = "projetos.txt";
    public static void main(String[] args) throws FileNotFoundException {
        int[] numEst = new int[MAXESTUDANTES];
        int[] ramoEst = new int[MAXESTUDANTES];
        int[] ectsInsc = new int[MAXESTUDANTES];
        int[] ectsConc = new int[MAXESTUDANTES];
        int[] projAtrib = new int[MAXESTUDANTES];
        int[] prefObtida = new int[MAXESTUDANTES];
        String[] nomeEst = new String[MAXESTUDANTES];
        float[] mediaEst = new float[MAXESTUDANTES];
        float[] pontEst = new float[MAXESTUDANTES];
        int[] codProj = new int[MAXESTUDANTES];
        String[] nomeProj = new String[MAXESTUDANTES];
        int[] ramoProj = new int[MAXESTUDANTES];
        int[] vagasDisp = new int[MAXESTUDANTES];
        int[] vagasOcup = new int[MAXESTUDANTES];
        int[][] prefs = new int[MAXESTUDANTES][5];
        int opcao;
        boolean carregado = false;
        do {
            menu();
            opcao = ler.nextInt();
            if (opcao == 1) {
                interpretarOpcao(opcao, numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib, codProj, nomeProj, ramoProj, vagasDisp, vagasOcup, prefs);
                carregado = true;
            } else if (opcao >= 2 && opcao <= 10) {
                if (!carregado) {
                    System.out.println("Precisa de carregar os dados nos ficheiros. Seleciona a opção 1 do menu.");
                } else {
                    interpretarOpcao(opcao, numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib, codProj, nomeProj, ramoProj, vagasDisp, vagasOcup, prefs);
                }
            }
        } while (opcao != 0);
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
    public static void interpretarOpcao(int opcao, int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] projAtrib, int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup, int[][] prefs) throws FileNotFoundException {
        int numEstudantes, numProj;
        switch (opcao) {
            case 1:
                numEstudantes = carregarDadosEstudantes(numEst, nomeEst, ramoEst, ectsInsc, ectsConc, mediaEst, pontEst, projAtrib);
                numProj = carregarDadosProjetos(codProj, nomeProj, ramoProj, vagasDisp, vagasOcup);
                carregarPreferencias(prefs, numEstudantes);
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
    public static String[] dividirLinha(String linha) {
        String[] dados = linha.split(";");
        for (int i = 0; i < dados.length; i++) {
            dados[i] = dados[i].trim();
        }
        return dados;
    }
    public static int carregarDadosEstudantes(int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] projAtrib) throws FileNotFoundException {
        Scanner inE = new Scanner(new File(PATH + FESTUDANTES));
        int total = 0;
        while (inE.hasNextLine()&& total<MAXESTUDANTES) {
            String linha = inE.nextLine().trim();
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                String[] dados = dividirLinha(linha);
                if (validarEstudante()) {
                    numEst[total] = Integer.parseInt(dados[0]);
                    nomeEst[total] = dados[1];
                    ramoEst[total] = Integer.parseInt(dados[2]);
                    ectsInsc[total] = Integer.parseInt(dados[3]);
                    ectsConc[total] = Integer.parseInt(dados[4]);
                    mediaEst[total] = Float.parseFloat(dados[5]);
                    pontEst[total] = calculoPA(mediaEst[total], ectsConc[total], ectsInsc[total]);
                    projAtrib[total] = 0;
                    System.out.print("Dados dos estudantes carregado.");
                    total++;
                } else {
                    System.out.print("Informações dos estudantes inaválidas.");
                }
            }
            inE.close();
        }
        return total;
    }
    public static float calculoPA(float x, int y, int z) {
        return x * ((float) y / z);
    }
    public static boolean validarEstudante() {}
    public static int carregarDadosProjetos(int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup) throws FileNotFoundException {
        int total = 0;
        Scanner inProj = new Scanner(new File(PATH + FPROJETOS));
        while (inProj.hasNextLine() && total<MAXPROJETOS) {
                String linha = inProj.nextLine().trim();
                if (!linha.isEmpty() && linha.charAt(0) != '#') {
                    String[] dados = dividirLinha(linha);
                    if (validarProjetos()) {
                        codProj[total] = Integer.parseInt(dados[0]);
                        nomeProj[total] = dados[1];
                        ramoProj[total] = Integer.parseInt(dados[2]);
                        vagasDisp[total] = Integer.parseInt(dados[3]);
                        vagasOcup[total] = 0;
                        System.out.print("Dados dos projetos carregado.");
                        total++;
                    } else {
                        System.out.print("Dados dos projetos inválidos.");
                    }
                }
        }
        inProj.close();
        return total;
    }
    public static boolean validarProjetos() {
    }
    public static void carregarPreferencias(int[][] prefs, int numEstudantes) throws FileNotFoundException {
        if (numEstudantes > MAXESTUDANTES) {
            System.out.print("Número máximo de estudantes atingido no ficheiro de preferências.");
        }
        Scanner inPref = new Scanner(new File(PATH + FPREFERENCIAS));
        int total= 0;
        while (inPref.hasNextLine() && total < numEstudantes) {
            String linha = inPref.nextLine().trim();
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                String[] dados = dividirLinha(linha);
                if (validarPreferencias(dados)) {
                    for (int j = 1; j <= MAXPREFS; j++) {
                        prefs[total][j - 1] = Integer.parseInt(dados[j]);
                        System.out.print("Dados carregados.");
                    }
                    total++;
                } else {
                    System.out.println("Preferências inválidas na linha. ");
                }
            }
        }
        inPref.close();
    }
    public static boolean validarPreferencias(){
    }
}

