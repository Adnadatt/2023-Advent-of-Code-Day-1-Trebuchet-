import java.io.*;
import java.util.LinkedList;
import java.util.Scanner;

class Main {
  public static void main(String[] args) {
    File file = new File("input.txt");
    Scanner scan = null;
    try {
      scan = new Scanner(file);
    } catch(FileNotFoundException e){}

    int total = 0;

    while(scan.hasNextLine()){
      String line = scan.nextLine();
      int a = 0;
      int b = 0;
      for(int i = 0; i<line.length();i++){
        if(Character.isDigit(line.charAt(i))){
          a = Integer.parseInt(line.substring(i,i+1));
          break;
        }
      }
      for(int i = line.length()-1; i>=0;i--){
        if(Character.isDigit(line.charAt(i))){
          b = Integer.parseInt(line.substring(i,i+1));
          break;
        }
      }
      total += 10*a + b;
    }
    System.out.println(total);
  }
}
