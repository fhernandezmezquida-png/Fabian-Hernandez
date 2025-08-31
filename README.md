# Fabian-Hernandez
import java.util.*;

class GrafoMatriz {
    private List<String> vertices;  
    private int[][] matriz;         

    public GrafoMatriz(int numVertices) {
        vertices = new ArrayList<>();
        matriz = new int[numVertices][numVertices];
    }

    public void agregarVertice(String v) {
        if (!vertices.contains(v) && vertices.size() < matriz.length) {
            vertices.add(v);
        }
    }

    public void agregarArista(String v1, String v2) {
        int i = vertices.indexOf(v1);
        int j = vertices.indexOf(v2);
        if (i != -1 && j != -1) {
            matriz[i][j] = 1;
            matriz[j][i] = 1; // No dirigido
        }
    }

    public void mostrarMatriz() {
        System.out.println("   " + vertices);
        for (int i = 0; i < vertices.size(); i++) {
            System.out.print(vertices.get(i) + " ");
            for (int j = 0; j < vertices.size(); j++) {
                System.out.print(" " + matriz[i][j]);
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {
        GrafoMatriz grafo = new GrafoMatriz(4);

        grafo.agregarVertice("A");
        grafo.agregarVertice("B");
        grafo.agregarVertice("C");
        grafo.agregarVertice("D");

        grafo.agregarArista("A", "B");
        grafo.agregarArista("B", "C");
        grafo.agregarArista("C", "D");
        grafo.agregarArista("D", "A");

        grafo.mostrarMatriz();
    }
}
