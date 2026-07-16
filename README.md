# tally - Sum numbers inside matching brackets

`tally` is a minimalist pipeline utility designed to scrape and aggregate 
numerical values nested within various bracket styles from text streams. 

It tracks and outputs distinct sums for four different bracket types:
* Parentheses: `( )`
* Square brackets: `[ ]`
* Curly braces: `{ }`
* Angle brackets: `< >`

It handles negative numbers, floating-point decimals, and ignores all 
intervening text. Built with zero non-core dependencies for maximum 
portability across vintage and modern POSIX environments.

---

### Installation

Drop the script into your local binary path and make it executable:

```bash
curl -sSL [https://raw.githubusercontent.com/BillyLyrical/tally/main/tally](https://raw.githubusercontent.com/BillyLyrical/tally/main/tally) > ~/bin/tally
chmod +x ~/bin/tally

```

---

### Usage

`tally` adapts its behaviour dynamically depending on how it is invoked.

#### 1. Pipeline Mode (Non-interactive)

If stdin is a pipe or file redirection, `tally` slurps the stream,
calculates the sums immediately, prints a single line of output, and exits.

```bash
# Pipe a text file directly
cat ledger.txt | tally

# Pass file paths as standard arguments
tally ledger_jan.txt ledger_feb.txt

```

#### 2. Interactive Terminal Mode

If run directly from a shell, `tally` enters an interactive multiline loop.
You can paste paragraphs of text freely. To run the calculation, type a
single dot `.` on its own line and hit enter.

```text
banjo@psycho:~$ tally
Tally Engine active. Paste your text freely.
Type a single dot '.' on a blank line to run the calculation.

tally: Received [15.50] gold coins from the merchant.
    : Paid (5.00) back to the tax collector.
    : {2} receipts filed.
    : .
 >>> (5)  [15.5]  {2}  <0> 

```

---

### Code Layout & Design

The utility is written in standard Perl 5. It avoids heavy parser frameworks,
instead opting for high-speed regular expression extraction.

```text
   Text Stream ---> [ Regex Filter ] ---> Accumulator ---> Output
                         |
           +-------------+-------------+
           |             |             |
        (\-?\d+)     \[\-?\d+\]     {\-?\d+}

```

### License

GPL-3.0-or-later. Built to stay out of your way and just get the job done.



