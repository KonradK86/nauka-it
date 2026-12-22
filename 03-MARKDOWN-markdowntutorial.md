# MARKDOWN

Data: 21.12.2026

## Co zrobiłem
- Przerobiłem tutorial dla początkujących na platformie markdowntutorial.com

## Co poznałem
- składnię/stylizację w markdown


## Czego się nauczyłem

### Podstawy
- `_(wyraz)_` - (pisanie kursywą)  _(wyraz)_
- `**(wyraz)**` - (pogrubienie)  **(wyraz)**
- `**_(wyraz)_**` - (pogrubienie i kursywa)  **_(wyraz)_**
- `**_(wyraz)_**` - (pogrubienie i kursywa)  **_(wyraz)_**
- `#` - (tworzenie nagłówka, ilość hashy odpowiada numerowi nagłówka, a więc wielości nagłówka. Aby utworzyć główny nagłówek, używamy jednego hasha (# Nagłówek pierwszy), gdzie na nagłówek numer trzy, używamy trzech hashy (### Nagłówek trzeci).)
- `!` - (wstawianie obrazka) np. !["Piękny tygrys"](https://upload.wikimedia.org/wikipedia/commons/5/56/Tiger.50.jpg) gdzie w nawiasach [] wpisujemy tekst alternatywny dla osób niewidomych a następnie w nawiasach () odnośnik 
- `![Ojciec założyciel][Ojciec]` - (wstawianie odnośnika) Nna dole strony Markdown zdefiniuje obraz dla tego znacznika, jak tutaj: [Ojciec]: http://octodex.github.com/images/founding-father.jpg. Gdzie [Ojciec] - jest znacznikiem a [Ojciec]: http://octodex.github.com/images/founding-father.jpg - odnośnikiem na końcu strony
- `>` - (tworzenie grawisu) np. > "mój czat jest super" - ważne aby grawis zaczynał się od nowej linijki inaczej się nie utworzy
- > "mój czat jest super"

aby grawis był grupowany razem należy znak `>` tworzyć w pustych linijkach np. tak
>Dawno, dawno temu...
>
>Za lasami...
>
>ZA górami...

- `*` - (tworzenie listy nieuporządkowanej) np. 
* mleko 
* woda
- `1.` - (tworzenie listy uporządkowanej) np. 
  1. mleko 
  2. woda
  3. cukier

- aby tworzyć podpunkty używamy wcięć 
* Rachunek różniczkowy, 
  * Profesor, 
  * Nie ma włosów, 
  * Często ubiera się na zielono
* Śpiewak operowy, 
   * Ma siwe włosy, 
   * Prawdopodobnie jest chory psychicznie

- `[x]` - (tworzenie listy z polem wyboru) np.
  
* [x] markdown
* [ ] markdown

- `nowa linia + 2x spacja` - (tworzenie twardego akapitu) 
- `nowa linia + Enter` - (tworzenie miękkiego akapitu)
- `|` - (tworzenie tabel) np.
  
| Metoda | Do czego |
| ---: |:--- |
| GET | pobranie danych |
| POST | utworzenie zasobu |

dwukropki w separatorze ustawiają wyrównanie: lewo :---, środek :---:, prawo ---:,
- `---` - (tworzenie linii poziomej) np.
    
---
- ` ```sql
SELECT * FROM klienci WHERE miasto = 'Łódź';
``` ` - tworzenie bloku kodu

## Z czym miałem problemy i jak je rozwiązałem
Nie było problemów