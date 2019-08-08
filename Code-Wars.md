```javascript
/*  CATEGORIZENEWMEMBER

The Western Suburbs Croquet Club has two categories of membership, Senior and Open. They would like your help with an application form that will tell prospective members which category they will be placed.
To be a senior, a member must be at least 55 years old and have a handicap greater than 7. In this croquet club, handicaps range from -2 to +26; the better the player the lower the handicap.
Input
Input will consist of a list of lists containing two items each. Each list contains information for a single potential member. Information consists of an integer for the person's age and an integer for the person's handicap.

Example Input
[[18, 20],[45, 2],[61, 12],[37, 6],[21, 21],[78, 9]]
Output
Output will consist of a list of string values (in Haskell: Open or Senior) stating whether the respective member is to be placed in the senior or open category.

Example Output
["Open", "Open", "Senior", "Open", "Open", "Senior"]
*/

function openOrSenior(data) {
    var data = [
        [45, 12],
        [55, 21],
        [19, -2],
        [104, 20]
    ];
    var categorie = [];

    for (var i = 0; i < data.length; i++) {
        for (var j = 0; j < data[i].lenght; j++) {
            if (data[j] >= 55) {

                if (data[j + 1] > 7) {
                    categorie.concat('Senior');
                } else {
                    categorie.concat('Open');
                }
            } else {
                categorie.concat('Open');
            }
        }
    }
    console.log(data + "," + categorie);
}



function openOrSenior(data) {
    var data = [
        [45, 12],
        [55, 21],
        [19, -2],
        [104, 20]
    ];
    var categorie = [];

    for (var i = 0; i < data.length; i++) {

        for (var j = 0; j < i; j++) {
            console.log('tableau ' + i);
            if (data[i][j] >= 55) {

                if (data[i][j + 1] > 7) {

                    categorie.concat('Senior');
                } else {
                    categorie.concat('Open');
                }
            } else {
                categorie.concat('Open');
            }
            console.log("sous " + j);
        }

    }
    console.log(data + "fzesgfvesg," + categorie);
}



function openOrSenior(data) {
    var data = [
        [45, 12],
        [55, 21],
        [19, -2],
        [104, 20]
    ];
    var categorie = [];

    for (var i = 0; i < data.length; i++) {
        for (var j = 0; j < data[i].length; j++) {

            if (data[i][j] >= 55 && data[i][j + 1] > 7) {
                categorie.push('Senior');
            } else {
                categorie.push('Open');
            }

        }

    }
    console.log(data + "fzesgfvesg," + categorie);
}




function openOrSenior(data) {

    var categorie = [];

    for (var i = 0; i < data.length; i++) {
        for (var j = 0; j < data[i].length; j++) {
            console.log((data[i][j + j]) + "  ok  " + (data[i][j + 1]));
            if (data[i][j + j] >= 55 && data[i][j + 1] > 7) {
                categorie.push('Senior');

            } else if (data[i][j + j] < 55 && data[i][j + 1] <= 7) {
                categorie.push('Open');
            }

        }

    }
    console.log(data + " " + categorie);
}


function openOrSenior(data) {

    var categorie = [];

    for (var i = 0; i < data.length; i++) {
        for (var j = 0; j < data[i].length; j++) {
            console.log((data[i][j + j]) + "  ok  " + (data[i][j + 1]));
            if (data[i][j + j] >= 55 && data[i][j + 1] > 7) {
                categorie.push('Senior');

            } else {
                categorie.push('Open');
            }

        }

    }
    console.log(data + " " + categorie);
}


function openOrSenior(data) {

    var categorie = [];

    for (var i = 0; i < data.length; i++) {
        for (var j = 0; j < data[i].length; j++) {
            console.log((data[i][j + j]) + "  ok  " + (data[i][j + 1]));
            if (data[i][j + j] >= 55) {

                if (data[i][j + 1] > 7) {

                    categorie.push('Senior');
                } else {
                    categorie.push('Open');
                }
            } else {
                categorie.push('Open');
            }

        }

    }
    console.log(data + " " + categorie);
}


function openOrSenior(data) {

    var categorie = [];

    for (var i = 0; i < data.length; i++) {


        if (data[i][0] >= 55 && data[i][1] > 7) {
            categorie.push('Senior');

        } else {
            categorie.push('Open');
        }

    }
    console.log(categorie);
}

/* MUMBLING
This time no story, no theory. The examples below show you how to write function accum:

Examples:

accum("abcd");    // "A-Bb-Ccc-Dddd"
accum("RqaEzty"); // "R-Qq-Aaa-Eeee-Zzzzz-Tttttt-Yyyyyyy"
accum("cwAt");    // "C-Ww-Aaa-Tttt"
The parameter of accum is a string which includes only letters from a..z and A..Z.

*/


function accum(s) {
    var a = ''
    for (var i = 0; i < s.length; i++) {

        a = a + s.toUpperCase[i] + s[i].repeat(i);
    }
    console.log(a);
}

function accum(s) {
    var a = ''
    for (var i = 0; i < s.length; i++) {

        a = a + s.toUpperCase()[i] + s[i].repeat(i);
        if (i < s.length - 1) {
            a = a + '-';
        }
    }
    console.log(a);
}

function accum(s) {
    var a = ''
    for (var i = 0; i < s.length; i++) {

        a = a + s.toUpperCase()[i] + s[i].toLowerCase().repeat(i);
        if (i < s.length - 1) {
            a = a + '-';
        }
    }
    console.log(a);
}

/* GET THE MIDDLE CHARACTER
You are going to be given a word. Your job is to return the middle character of the word. If the word's length is odd, return the middle character. If the word's length is even, return the middle 2 characters.

#Examples:
Kata.getMiddle("test") should return "es"
Kata.getMiddle("testing") should return "t"
Kata.getMiddle("middle") should return "dd"
Kata.getMiddle("A") should return "A"
*/


function getMiddle(s) {
    if (s.length % 2 == 0) {
        console.log(s[(s.length / 2) - 1] + s[s.length / 2] + "premier");
    } else if (s.length % 2 == 1) {
        if (s.length / 2 == (s.length / 2) - 1) {
            console.log(s[s.length / 2].repeat(1) + "deuxieme");
        } else {
            console.log(s[(s.length / 2) - 0.5] + "troisieme");
        }
    } else {
        console.log(s + "quatrieme");
    }
}


function getMiddle(s) {
    if (s.length % 2 == 0) {
        return (s[(s.length / 2) - 1] + s[s.length / 2]);
    } else if (s.length % 2 == 1) {
        if (s.length / 2 == (s.length / 2) - 1) {
            return (s[s.length / 2].repeat(1));
        } else {
            return (s[(s.length / 2) - 0.5]);
        }
    } else {
        return (s);
    }
}

/* Highest and Lowest
In this little assignment you are given a string of space separated numbers, and have to return the highest and lowest number.

Example:

highAndLow("1 2 3 4 5"); // return "5 1"
highAndLow("1 2 -3 4 5"); // return "5 -3"
highAndLow("1 9 3 4 -5"); // return "9 -5"
*/

function highAndLow(numbers) {
    var min, max = 0;
    for (var i = 0; i < numbers.length; i++) {
        if (numbers[i] > max) {
            max = numbers[i];
        } else if (numbers[i] < min) {
            min = numbers[i];
        }
    }
    return (max + min);
}

function highAndLow(numbers) {

    var n = numbers.split(" ");
    return (n.Math.max() + " " + n.Math.min());

}


var n = numbers.split(" ");
return (Math.max(n) + " " + Math.min(n));

function highAndLow(numbers) {

    var numbers = numbers.split(" ");


    var min, max = 0;
    for (var i = 0; i < numbers.length; i++) {
        if (numbers[i] > max) {
            max = numbers[i];
        } else if (numbers[i] < min) {
            min = numbers[i];
        }
    }
    return (max + min);
}

function highAndLow(numbers) {

    var num = numbers.split(" ");
    var min, max = 0;
    for (var i = 0; i < num.length; i++) {
        if (num[i] > max) {
            max = num[i];
        } else if (num[i] < min) {
            min = num[i];
        }
    }
    return (max + min);
}

function highAndLow(numbers) {

    var nombres = numbers.split(" ");
    var max = Math.max.apply(null, nombres);
    var min = Math.min.apply(null, nombres);
    max = -Infinity, min = +Infinity;

    for (var i = 0; i < nombres.length; i++) {
        if (nombres[i] > max)
            max = nombres[i];
        if (nombres[i] < min)
            min = nombres[i];
    }
    return (max + " " + min);
}

function highAndLow(numbers) {
    var arr = numbers.split(" ");
    return Math.max.apply(null, arr) + ' ' + Math.min.apply(null, arr);
}


function even_or_odd(number) {
    if (number % 2 == 0) {
        return ("Even");
    } else {
        return ("Odd");
    }
}

function getCount(str) {
    var vowelsCount = 0;
    for (var i = 0; i < str.length; i++) {
        if (str[i] == "a" || str[i] == "e" || str[i] == "i" || str[i] == "o" || str[i] == "u") {
            vowelsCount = vowelsCount + 1;
        }
    }

    return vowelsCount;
}

/* Retourner le nombre de voyelle dans une phrase avec RegExp*/
return str.replace(/[^aeiou]/gi, '').length;



/*Retourner la phrase sans les voyelles
Trolls are attacking your comment section!
A common way to deal with this situation is to remove all of the vowels from the trolls' comments, neutralizing the threat.
Your task is to write a function that takes a string and return a new string with all vowels removed.
For example, the string "This website is for losers LOL!" would become "Ths wbst s fr lsrs LL!".
*/

function disemvowel(str) {
    return str.replace(/[aeiou]/gi, '');
}


function greet(name) {

    if (name === "Johnny") {
        return "Hello, my love!";
    }
    return "Hello, " + name + "!";
}

function greet(name) {
    return "Hello, " + (name == "Johnny" ? "my love" : name) + "!";
}
/*  Si c'est vrai, retourne élement avant :      sinon retourne element apres :
                condition? true:false        */

function boolToWord(bool) {
    return bool ? 'Yes' : 'No';
}


function countSheeps(arrayOfSheep) {
    var cpt = 0;
    for (var i = 0; i < arrayOfSheep.length; i++) {
        if (arrayOfSheep[i] == true) {
            cpt = cpt + 1;
        } else if (arrayOfSheep[i] == null || arrayOfSheep[i] == undefined) {
            return ("There are no sheeps at all");
        }
    }
    return ("There are " + cpt + " sheeps in total");
}

function countSheeps(arrayOfSheep) {
    var cpt = 0;
    for (var i = 0; i < arrayOfSheep.length; i++) {
        if (arrayOfSheep[i] == true) {
            cpt = cpt + 1;
        } else if (arrayOfSheep[i] == null || arrayOfSheep[i] == undefined) {
            return ("There are no sheeps at all");
        }
    }
    console.log(cpt + "," + "There are " + cpt + " sheeps in total");
}

function countSheeps(arrayOfSheeps) {
    return arrayOfSheeps.filter(Boolean).length;
}

String.prototype.toJadenCase = function () {
    // var arr = n.split(" ") ;
    var n = "How can mirrors be real if our eyes aren't real";
    var a = "";
    for (var i = 0; i < n.length; i++) {
        if (n[i] == " ") {
            a = a + n[i];
            a = a + n[i + 1].toUpperCase();
            i++;
        } else {
            a = a + n[i];
        }
    }
    return (a);
}


/*Jaden Casing Strings
Not Jaden-Cased: "How can mirrors be real if our eyes aren't real"
Jaden-Cased:     "How Can Mirrors Be Real If Our Eyes Aren't Real"*/

String.prototype.toJadenCase = function () {

    var a = this[0].toUpperCase();
    for (var i = 1; i < this.length; i++) {

        if (this[i] == " ") {
            a = a + this[i];
            a = a + this[i + 1].toUpperCase();
            i++;
        } else {
            a = a + this[i];
        }
    }
    return (a);
}

String.prototype.toJadenCase = function () {
    return this.split(" ").map(function (word) {
        return word.charAt(0).toUpperCase() + word.slice(1);
    }).join(" ");
}

/*map(): réutiliser les valeurs de la fonction

  slice(): renvoie un tableau avec une indication de début et de fin (non inclut)   
var a = ['zéro', 'un', 'deux', 'trois'];
var sliced = a.slice(1, 3);
console.log(sliced); // ['un', 'deux']

  charAt(): renvoie le caractère à la position spécifiée

  join() : convertie un tableau en une chaine de caractère
var a = ['Air', 'Eau', 'Feu'];
a.join();    // 'Air,Eau,Feu'
a.join('-'); // 'Air-Eau-Feu'

  split():permet de diviser une chaîne de caractères à partir d'un séparateur pour fournir un tableau de sous-chaînes.

var myString = "Hello World. How are you doing?";
var splits = myString.split(" ", 3);
console.log(splits);  //["Hello", "World.", "How"]

   sort() trie les éléments d'un tableau, dans ce même tableau, et renvoie le tableau. le Trie selon l'unicode
var fruit = ["pommes", "bananes", "Cerises"];
fruit.sort(); // ["Cerises", "bananes", "pommes"];
var scores = [1, 2, 10, 21];
scores.sort(); // [1, 10, 2, 21]
*/

function descendingOrder(n) {
    var a = [];
    var b = n.toString();
    for (var i = 0; i < b.length; i++) {
        a = a.concat(b[i]);
    }

    return (parseInt(a.sort().reverse().join().replace(/[,]/gi, '')))

}

function descendingOrder(n) {
    return parseInt(String(n).split('').sort().reverse().join(''))
}



// 8 kyu    Sum of positive

function positiveSum(arr) {
    var sum = [];
    if (arr != []) {
        for (var i = 0; i < arr.length; i++) {
            if (arr[i] > 0) {
                sum = sum.push(i)
            }
            return sum;
        }
    } else {
        return 0;
    }
}

function positiveSum(arr) {
    var sum = 0;
    if (arr != []) {
        for (var i = 0; i < arr.length; i++) {
            if (arr[i] > 0) {
                sum = sum + arr[i];
            }
        }
        return sum;
    } else {
        return 0;
    }
}
/*function positiveSum(arr) {
   return arr.reduce((a,b)=> a + (b > 0 ? b : 0),0);
}
*/

function calculator(a, b, sign) {
    var n = 0;
    if (sign == "+" || "-" || "*" || "/") {
        n = a + sign + b;
        return (n.replace(/'/g, 'A'));
    } else {
        return "unknown value"
    }
}

function calculator(a, b, sign) {
    if (sign == "+" || sign == "-" || sign == "*" || sign == "/" || isNaN(a) == false || isNaN(b) == false) {
        return a + sign + b;
    } else {
        return "unknown value";
    }
}

function DNAStrand(dna) {

    var mapObj = {
        A: "T",
        T: "A",
        C: "G",
        G: "C"

    };
    dna = dna.replace(/A|T|C|G/gi, function (matched) {
        return mapObj[matched];
    });
    return dna;
}
var replaced = dna.replace(/A/gi, "T").replace(/T/gi, "A").replace(/C/gi, "G").replace(/G/gi, "C");
return replaced;

dna = dna.replace(/A|T|C|G/gi, function (matched) {
    return dna[matched];
});

var result = {
    A: "T",
    T: "A",
    C: "G",
    G: "C"
};

var mapObj = {
    A: "T",
    T: "A",
    C: "G",
    G: "C"
};

var re = new RegExp(Object.keys(mapObj).join("|"), "gi");
dna = dna.replace(re, function (matched) {
    return mapObj[matched];
});



function sumArray(array) {
    var min = Math.min.apply(null, array),
        max = Math.max.apply(null, array);
    var count = 0;
    if (array != null) {
        for (var i = 0; i < array.length; i++) {
            count = array[i] + count;
        }
        return (count - (min + max));
    }
    return 0;
}

function sumArray(array) {
    var min = Math.min.apply(null, array),
        max = Math.max.apply(null, array);
    var count = 0;
    if (array == null || array == 0 || array << 0) {
        return 0;
    }
    for (var i = 0; i < array.length; i++) {
        count = array[i] + count;
    }
    return (count - (min + max));
}

function digitize(n) {
    return ('' + n).split('').map(Number).reverse();
}

function squareDigits(num) {
    var a = 0;
    a = ('' + num).split('').map(function (x) {
        return (x * x)
    }).join('');
    return parseInt(a);

}





function isAllPossibilities(x) {
    var a = x.length - 1;
    var cpt = 0;
    var zero = 0;
    for (var i = 0; i < x.length; i++) {
        if (a < x[i]) cpt = cpt + 1;
        else if (x[i] == 0) zero = zero + 1;
    }

    return (cpt > 0 || zero > 1 || typeof x[0] === 'undefined' || x[0] === null) ? false : true;
}

function squareSum(numbers) {
    var sum = numbers.reduce(add, 0);

    function add(a, b) {
        //return Math.pow(a,2) + Math.pow(b,2);
        return a + b * b;
    }
    return sum;

    /*for (var i=0; i>0; i++){
    var numbersSquare = [];
    var c, d;
    c= Math.pow(numbers[i],2);
    d.push(c);
    }
    var sum = d.reduce(function (a, b) {
      return a + b;
    }, 0);
    */
    //var sum = numbers.reduce((a,b) => a + b, 0);
    // return numbers.reduce(Math.pow(numbers,2));
    /*
    var a;
    var b=[];
    for (var i=0; i>0; i++){
      a=Math.pow(numbers[i],2);
      b.push(a);
    }
    return b;
    */
}

/*
function squareSum(numbers){
  return numbers.reduce(function(sum, n){
    return (n*n) + sum;
  }, 0)
}



function squareSum(numbers){
  var sum = 0;
  numbers.forEach(function(n) {
    sum += n * n
  });
  return sum;
}}

*/



decodeMorse = function (morseCode) {
    var ref = {
        '.-': 'a',
        '-...': 'b',
        '-.-.': 'c',
        '-..': 'd',
        '.': 'e',
        '..-.': 'f',
        '--.': 'g',
        '....': 'h',
        '..': 'i',
        '.---': 'j',
        '-.-': 'k',
        '.-..': 'l',
        '--': 'm',
        '-.': 'n',
        '---': 'o',
        '.--.': 'p',
        '--.-': 'q',
        '.-.': 'r',
        '...': 's',
        '-': 't',
        '..-': 'u',
        '...-': 'v',
        '.--': 'w',
        '-..-': 'x',
        '-.--': 'y',
        '--..': 'z',
        '.----': '1',
        '..---': '2',
        '...--': '3',
        '....-': '4',
        '.....': '5',
        '-....': '6',
        '--...': '7',
        '---..': '8',
        '----.': '9',
        '-----': '0',
    };
    return morseCode.split('  ').map(a => a.split(' ').map(b => ref[b]).join('')).join(' ');

}























//Sum of Digits / Digital Root
function digital_root(n) {
    var tab = n.toString().split('');
    var digits = n.toString().split('').join("");
    var addition = 0;
    var somme = 0;
    if (n > 0) {
        for (var i = 0; i < tab.length; i++) {
            addition = parseInt(digits[i]) + addition;
        }
        if (addition.toString().split('').length > 1) {
            var digitAfter = addition.toString().split('').join("");
            for (var j = 0; j < addition.toString().split('').length; j++) {
                somme = parseInt(digitAfter[j]) + somme;
            }
            return somme;
        }
        return addition;
    } else return n;
}


function digital_root(n) {
    var lettreN = String(n);
    var somme = 0;
    if (n < 10) return n;

    for (var i = 0; i < lettreN.length; i++) {
        somme = somme + Number(lettreN[i]);
    }
    return digital_root(somme);

}

function digital_root(n) {
    if (n < 10)
        return n;

    for (var sum = 0, i = 0, n = String(n); i < n.length; i++)
        sum += Number(n[i]);

    return digital_root(sum);
}


function digital_root(n) {
    return (n - 1) % 9 + 1;
}

//Détail
const correct = n => (n - 1) % 9 + 1;
const incorrect = n => n % 9;
const both = n => ({
    correct: correct(n),
    incorrect: incorrect(n)
});

let n = 0;
let i = 100;
while (i--) {
    const out = both(n);
    n++;
    console.log(`${n}: ${out.correct} | ${out.incorrect}`);
}


function findOdd(A) {
    var tab = [];
    var cpt = 0;
    for (var i = 0; i < A.length; i++) {
        if (A[i] % 2 != 0) {
            tab.push(A[i]);
            cpt++;
        }

    }
    console.log(cpt);
    console.log(tab);

    return 0;
}

function findOdd(A) {
    var ob = {
        chiffre: cpt
    };
    for (var key in ob) {
        if (x) {

        }
    }
}


//7kyu Exes and Ohs


function XO(str) {
    var stra = str.toLowerCase().split("");
    var nbX = 0;
    var nbO = 0;
    for (var i = 0; i < stra.length; i++) {
        if (stra[i] == "x") {
            nbX = nbX + 1;
        } else if (stra[i] == "o") {
            nbO = nbO + 1;
        }
    }
    return (nbX == nbO ? true : false);

}

function XO(str) {
    let x = str.match(/x/gi);
    let o = str.match(/o/gi);
    return (x && x.length) === (o && o.length);
}


const XO = str => {
    str = str.toLowerCase().split('');
    return str.filter(x => x === 'x').length === str.filter(x => x === 'o').length;
}



function XO(str) {
    var a = str.replace(/x/gi, ''),
        b = str.replace(/o/gi, '');
    return a.length === b.length;
}




function intToEnglish(number) {
    var valeur = [
        "zero", "one", "two", "three", "four", "five",
        "six", "seven", "eight", "nine", "ten",
        "eleven", "twelve", "thirteen", "fourteen", "fifteen",
        "sixteen", "seventeen", "eighteen", "nineteen"
    ];

    var dizaines = ["", "", "twenty", "thirty", "forty", "fifty",
        "sixty", "seventy", "eighty", "ninety"
    ];

    var saut = ["", "thousand", "million", "milliard", "billion",
        "billiard", "trillion", "quadrillion", "quintillion"
    ];

    var number = 13456987654;
    //45678965431
    var inverse = number.toString().split("").reverse().join("");
    var separerParTrois = inverse.match(/.{1,3}/g);
    for (var i = 0; i < separerParTrois.length; i++) {
        separerParTrois[i][0]
    }
}

for (var i = 0; i < separerParTrois.length; i++) {
    if (separerParTrois[i][0] !== undefined) {
        if (separerParTrois[i][1] !== undefined) {
            if (separerParTrois[i][2] !== undefined) {
                console.log(i + " 1  " + separerParTrois[i][0] + separerParTrois[i][1] + separerParTrois[i][2]);
            } else {
                console.log(i + " 2  " + separerParTrois[i][0] + separerParTrois[i][1]);
            }
        } else {
            console.log(i + " 3  " + separerParTrois[i][0]);
        }
    }
}




function intToEnglish(number) {
    const simple = ["zero", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
    const decade = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"];
    const big = ["hundred", "thousand", "million", "billion", "trillion", "quadrillion"];

    let result = "";
    number = 586658765;
    const numberToString = number.toString();
    const separateAllThreeeNumber = numberToString.match(/.{1,3}/g);
    let lengthNumberOfCompartiment = separateAllThreeeNumber.length;
    let lengthNumberOfCompartimentIndex = lengthNumberOfCompartiment;

    for (let index = 0; index < separateAllThreeeNumber.length; index++) {
        const e = separateAllThreeeNumber[index];
        lengthNumberOfCompartimentIndex = lengthNumberOfCompartimentIndex - 1;
        if (e.length > 2) {

            const onSplitElement = e.match(/.{1}/g);
            console.log(onSplitElement);
            const firstNumber = onSplitElement[0];
            const other = onSplitElement[1] + onSplitElement[2];
            console.log(other);
            const firstNumberTranslate = simple[firstNumber] + ' ' + big[0];

            if (other > 19) {

                const firstNumberOther = onSplitElement[1];
                const lastnNumberOther = onSplitElement[2];
                const firstNumberOtherTranslate = decade[firstNumberOther - 2]
                const lastnNumberOtherTranslate = simple[lastnNumberOther];

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
        }

    }
    console.log('result => ', result);
}




function intToEnglish(number) {
    const simple = ["zero", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
    const decade = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"];
    const big = ["hundred", "thousand", "million", "billion", "trillion", "quadrillion"];

    let result = "";
    number = 86658765;
    const numberToString = number.toString();
    const separateAllThreeeNumber = numberToString.match(/.{1,3}/g);
    let lengthNumberOfCompartiment = separateAllThreeeNumber.length;
    
    let lengthNumberOfCompartimentIndex = lengthNumberOfCompartiment;

    for (let index = 0; index < separateAllThreeeNumber.length; index++) {
        const e = separateAllThreeeNumber[index];
        lengthNumberOfCompartimentIndex = lengthNumberOfCompartimentIndex - 1;
        if (e.length > 2) {

            const onSplitElement = e.match(/.{1}/g);
            const firstNumber = onSplitElement[0];
            const other = onSplitElement[1] + onSplitElement[2];
            const firstNumberTranslate = simple[firstNumber] + ' ' + big[0];

            if (other > 19) {

                const firstNumberOther = onSplitElement[1];
                const lastnNumberOther = onSplitElement[2];
                const firstNumberOtherTranslate = decade[firstNumberOther - 2]
                const lastnNumberOtherTranslate = simple[lastnNumberOther];

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
        }

    }
    console.log('result => ', result);
}

function intToEnglish(number) {
    var simple = ["zero", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
    var decade = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"];
    var big = ["hundred", "thousand", "million", "billion", "trillion", "quadrillion"];

    var result = "";
    number = 86658765;
    var numberToString = number.toString();
    var separateAllThreeeNumber = numberToString.match(/.{1,3}/g);   // ["866", "587", "65"]
    var lengthNumberOfCompartiment = separateAllThreeeNumber.length;   //3
    var lengthNumberOfCompartimentIndex = lengthNumberOfCompartiment;   //3
    for (var index = 0; index < separateAllThreeeNumber.length; index++) {
        var e = separateAllThreeeNumber[index]; //866 //587 //65
        lengthNumberOfCompartimentIndex = lengthNumberOfCompartimentIndex - 1; //3 //2 //1 //0
        if (e.length > 2) {

            var onSplitElement = e.match(/.{1}/g);  //["8", "6", "6"]    //["5", "8", "7"]
            var firstNumber = onSplitElement[0];   //8       //5  
            var other = onSplitElement[1] + onSplitElement[2]; //66         //87
            var firstNumberTranslate = simple[firstNumber] + ' ' + big[0];  //eight hundred   //five hundred

            if (other > 19) {

                var firstNumberOther = onSplitElement[1];  //6    //8
                var lastnNumberOther = onSplitElement[2];  //6    //7
                var firstNumberOtherTranslate = decade[firstNumberOther - 2]  //sixty   //eighty
                var lastnNumberOtherTranslate = simple[lastnNumberOther];   //six   //seven

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
        }

    }
    console.log('result => ', result);
}

function intToEnglish(number) {
    var simple = ["zero", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
    var decade = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"];
    var big = ["hundred", "thousand", "million", "billion", "trillion", "quadrillion"];

    var result = "";
    number = 86658765;
    var formatNumber = number.toLocaleString(); //86 658 765
    //need '86 658 765' 
    //var numberToString = number.toString();
    
    var stringToArray = formatNumber.split(' ');
    console.log(stringToArray);
    var separateAllThreeeNumber = numberToString.match(/.{1,3}/g); // ["866", "587", "65"]
    var lengthNumberOfCompartiment = separateAllThreeeNumber.length; //3
    var lengthNumberOfCompartimentIndex = lengthNumberOfCompartiment; //3
    for (var index = 0; index < separateAllThreeeNumber.length; index++) {
        var e = separateAllThreeeNumber[index]; //866 //587 //65
        lengthNumberOfCompartimentIndex = lengthNumberOfCompartimentIndex - 1; //3 //2 //1 //0

        if (e.length > 2) {
            var onSplitElement = e.match(/.{1}/g); //["8", "6", "6"]    //["5", "8", "7"]
            var firstNumber = onSplitElement[0]; //8       //5  
            var other = onSplitElement[1] + onSplitElement[2]; //66         //87
            var firstNumberTranslate = simple[firstNumber] + ' ' + big[0]; //eight hundred   //five hundred

            if (other > 19) {

                var firstNumberOther = onSplitElement[1]; //6    //8
                var lastnNumberOther = onSplitElement[2]; //6    //7
                var firstNumberOtherTranslate = decade[firstNumberOther - 2] //sixty   //eighty
                var lastnNumberOtherTranslate = simple[lastnNumberOther]; //six   //seven

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
        }

    }
    console.log('result => ', result);
}

function intToEnglish(number) {
    var simple = ["zero", "one", "two", "three", "four", "five", "six", "seven", "eight", "nine", "ten", "eleven", "twelve", "thirteen", "fourteen", "fifteen", "sixteen", "seventeen", "eighteen", "nineteen"];
    var decade = ["twenty", "thirty", "forty", "fifty", "sixty", "seventy", "eighty", "ninety"];
    var big = ["hundred", "thousand", "million", "billion", "trillion", "quadrillion"];

    var result = "";
    number = 86658765;
    var numberToString = number.toString();
    var separateAllThreeeNumber = numberToString.match(/.{1,3}/g);   // ["866", "587", "65"]
    var lengthNumberOfCompartiment = separateAllThreeeNumber.length;   //3
    var lengthNumberOfCompartimentIndex = lengthNumberOfCompartiment;   //3
    for (var index = 0; index < separateAllThreeeNumber.length; index++) {
        var e = separateAllThreeeNumber[index]; //866 //587 //65
        lengthNumberOfCompartimentIndex = lengthNumberOfCompartimentIndex - 1; //3 //2 //1 //0
        
         var onSplitElement = e.match(/.{1}/g);  //["8", "6", "6"]    //["5", "8", "7"]
         var firstNumber = onSplitElement[0];   //8       //5  
         if (e.length == 2){
            var other = onSplitElement[1] + onSplitElement[2]; //66         //87
            var firstNumberTranslate = simple[firstNumber] + ' ' + big[0];  //eight hundred   //five hundred

            if (other > 19) {

                var firstNumberOther = onSplitElement[1];  //6    //8
                var lastnNumberOther = onSplitElement[2];  //6    //7
                var firstNumberOtherTranslate = decade[firstNumberOther - 2]  //sixty   //eighty
                var lastnNumberOtherTranslate = simple[lastnNumberOther];   //six   //seven

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
         }
        
        if (e.length > 2) {

            var other = onSplitElement[1] + onSplitElement[2]; //66         //87
            var firstNumberTranslate = simple[firstNumber] + ' ' + big[0];  //eight hundred   //five hundred

            if (other > 19) {

                var firstNumberOther = onSplitElement[1];  //6    //8
                var lastnNumberOther = onSplitElement[2];  //6    //7
                var firstNumberOtherTranslate = decade[firstNumberOther - 2]  //sixty   //eighty
                var lastnNumberOtherTranslate = simple[lastnNumberOther];   //six   //seven

                if (lengthNumberOfCompartimentIndex != 0) {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate + ' ' + big[lengthNumberOfCompartimentIndex] + ' ';
                } else {
                    result += firstNumberTranslate + ' ' + firstNumberOtherTranslate + ' ' + lastnNumberOtherTranslate;
                }
            }
        }

    }
    console.log('result => ', result);
}

/* Regex validate PIN code  7kyu
ATM machines allow 4 or 6 digit PIN codes and PIN codes cannot contain anything but exactly 4 digits or exactly 6 digits.
If the function is passed a valid PIN string, return true, else return false.
eg:
validatePIN("1234") === true
validatePIN("12345") === false
validatePIN("a234") === false
*/

function validatePIN(pin) {
    return /^(\d{4}|\d{6})$/.test(pin)
}

function validatePIN (pin) {
    return  (pin.length == 4 || pin.length == 6) && parseInt(pin) == pin
}


```