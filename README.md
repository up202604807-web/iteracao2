import java.io.FileNotFoundException;
import java.io.File;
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
        float[] mediaEst = new float[MAXESTUDANTES];
        float[] pontEst = new float[MAXESTUDANTES];
        int nEst = 0;
        int[] codProj = new int[MAXESTUDANTES];
        int[] ramoProj = new int[MAXESTUDANTES];
        int[] ramoEst = new int[MAXESTUDANTES];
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
    public static int carregarDadosEstudantes(int[] numEst, String[] nomeEst, int[] ramoEst, int[] ectsInsc, int[] ectsConc, float[] mediaEst, float[] pontEst, int[] projAtrib) throws FileNotFoundException {
        int total;
        Scanner inE = new Scanner(new File("estudantes.txt"));
        String linha = inE.nextLine().trim();
        for (total = 0; inE.hasNextLine(); total++)
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                if (total >= MAXESTUDANTES) {
                    System.out.print("Numero máximo de estudantes atingido.");
                } else {
                    String[] dados = linha.split(";");
                    for (int i = 0; i < dados.length; i++) {
                        dados[i] = dados[i].trim();
                    }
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
    public static boolean validarEstudante() {
    }
    public static int carregarDadosProjetos(int[] codProj, String[] nomeProj, int[] ramoProj, int[] vagasDisp, int[] vagasOcup) throws FileNotFoundException {
        int total;
        Scanner inProj = new Scanner(new File("projetos.txt"));
        String linha = inProj.nextLine().trim();
        for (total = 0; inProj.hasNextLine(); total++)
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                if (total >= MAXPROJETOS) {
                    System.out.print("Numero máximo de projetos atingido.");
                } else {
                    String[] dados = linha.split(";");
                    for (int i = 0; i < dados.length; i++) {
                        dados[i] = dados[i].trim();
                    }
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
                inProj.close();
            }
        return total;
    }
    public static boolean validarProjetos() {
    }
    public static void carregarPreferencias(int[][] prefs, int numEstudantes) throws FileNotFoundException {
        Scanner inPref = new Scanner(new File("preferencias.txt"));
        for (int i = 0; i < numEstudantes; i++) {
            String linha = inPref.nextLine().trim();
            if (!linha.isEmpty() && linha.charAt(0) != '#') {
                String[] dados = linha.split(";");
                for (int k = 0; k < dados.length; k++) {
                    dados[k] = dados[k].trim();
                }
                if (validarPreferencias()) {
                    for (int j = 0; j < 6; j++) {
                        prefs[i][j] = Integer.parseInt(dados[j]);
                    }
                }
                else{
                    System.out.print("Preferencias inválidas.");
                }
            }if(numEstudantes>MAXESTUDANTES){
                System.out.print("Numero de estudantes máximos atingidos nas preferencias.");
            }
        }inPref.close();
    }
    public static boolean validarPreferencias() {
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
    public static float[] calcEficacia(int[] ectsInsc, int[] ectsConc, int nEst) {
        float[] eficacia = new float[nEst];
        for (int i = 0; i < nEst; i++) {
            if (ectsInsc[i] != 0) {
                eficacia[i] = (float) ectsConc[i] / ectsInsc[i];
            } else {
                eficacia[i] = 0;
            }
        }
        return eficacia;
    }
    public static float[] calcPA(float[] mediaEst, float[] eficacia, int nEst) {
        float[] pontEst = new float[nEst];
        for (int i = 0; i < nEst; i++) {
            pontEst[i] = mediaEst[i] * eficacia[i];
        }
        return pontEst;
    }
    public static boolean verificarEP(int[] ramoEst, int[] ramoProj, int i, int j) {
        return ramoEst[i] == ramoProj[j];
    }
    public static int prioridades(int i, int j, int[] numEst, int[] ectsConc, float[] mediaEst, float[] pontEst) {
        if (pontEst[j] > pontEst[i]) {
            return j;
        } else if (pontEst[j] < pontEst[i]) {
            return i;
        } else if (ectsConc[j] > ectsConc[i]) {
            return j;
        } else if (ectsConc[j] < ectsConc[i]) {
            return i;
        } else if (mediaEst[j] > mediaEst[i]) {
            return j;
        } else if (mediaEst[j] < mediaEst[i]) {
            return i;
        } else if (numEst[j] < numEst[i]) {
            return j;
        } else {
            return i;
        }
    }
}

