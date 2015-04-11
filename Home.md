Welcome to the Hangman_github wiki!

# Stuff to think about
* Global variables are evil, pass arguments to functions instead of using globals. If you want to use globals for parametrization, put them at the top of the file and consider them as CONSTANTS that are Never Modifed by the Code.  For example, hard coded path names, if you want to use such things...
* never call functions directly from the file, encapsulate all calls in other functions. If you create the function below, you solve all the problems

```python
def play():
    theWord = chooseWord(wordlist).lower() 
    hangman(theWord, max(8,len(theWord)),[])
```
