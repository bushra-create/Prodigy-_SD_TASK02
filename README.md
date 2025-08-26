import java.util.*;
import java.util. Random;
class guessgame
{
public static void main()
{
Scanner sc= new Scanner (System. in) ;
Random random=new Random(); 
int numbertoguess=random.nextInt(100)+1;
int guess, int attempts=0;
System. out.println("guess anumber");
System.out.println("enter your guess");
guess=sc. nextInt() ;
attempts++;
do
{
if (guess› numbertoguess)
System. out.println("too high");
else if(guess<numbertoguess)
System, out printin("too low"):
else
System. out. printin("congratulations youve guessed the right number");
}
while (guess! =numbertoguess) ;
System.out printin("the number of attempts taken are"+attempts) ;
}}
