# BnyScheme
BnyScheme (short for Bunny's Nutritional Information Scheme (I, L3pu5, am Bunny from the Internet living in Australia and loving computers)) is a scheme for shorthand nutritional information. BnyScheme aims to textually represent nutirtional information in products in an easily encodable fashion such that QR codes can be created to shorthand implement the scheme and text can be used to quickly convey nutritional information. BnyScheme is intended to be read as a textualvector. BnyScheme was written by my in entirety, there are no clankers here, just rabbits. I wrote BnyScheme `0` while flying in an airplane on a delayed layover in Sydney to Brisbane on 19/12/2026.

## Metadata

| Title | Value | 
| -- | -- |
| Document Version | v0.1 |
| Scheme Version | `0`, `BnyScheme:0` |
| Author        | L3pu5 (https://github.com/l3pu5, https://lepus.site) |
| Home | https://github.com/l3pu5/BnyScheme |

For all questions and contributions please mail me at mailto:lepus@lepus.site

# Scheme

The following is the form of the BnyScheme text vector
`
bny://<Version><Control>/[FACT+]
`. Where the '//' is problematic a '+' character is also canonically correct. Note that the '+' is a literal ASCII `0x43` and not a URL-encoded space; the character should be a literal '+' after decoding, that is, `bny 0a/P12` should be considered an invalid vector. 

```
bunnySchemeT    := "bny+" <metadata> "/" <factlist>
bunnySchemeV    := "bny://" <metadata> "/" <factList>
metadata        := <version> | <version> <control>
version         := <hex> 
control         := <hex>
factList        := <fact> "/" | <fact> "/" <factList>
fact            := <label> | <label> <value> | <label> "+" <extendedValue>
value           := <literalNumericValueWithoutUnit> 
extendedValue   := <UnmanagedStringLiteralWithout'/'>
hex             := "a" | "b" | "c" | "d" | "e" | "f" | <digit>
digit           := "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
label           := <labelStatic> | <labelGeneric> | <warningLabel>
warningLabel    := "W!C" <allergenLabel> | "W!M" <allergenLabel>
labelGeneric    := <textContent> ":" <literalNumericValueWithoutUnit>
labelStatic     := "E" | "C" | "F" | "P"
allergenLabel   := "tN" | "P" |  <UnmanagedStringLiteralWithout'/'>

ingetrityBlock  := "IA:+" <UnmanagedStringLiteralWithout'/'> "/" "IG:+" <UnmanagedStringLiteralWithout'/'> "/" "IV:+" <UnmanagedStringLiteralWithout'/'> 
```

The following vectors all encode for a 220 calorie item with 12g Protein, 12g Carb, 1g Fat:
```
bny://0/E220/P12/C12/F1/
bny://00/E220/P12/C12/F1/
bny+0/E220/P12/C12/F1/
bny+00/E220/P12/C12/F1/
bny+01/E920/P12/C12/F1/
bny://01/E920/P12/C12/F1/
```

**NOTE** In the fully correct version of BnyScheme the trailing '/' is included. However, it is also valid to drop the final '/' character.

## Integrity 
BnyScheme provides the integrity block as an optional component to the vector. This is the recommended way to perform integrity within BnyScheme. To construct an integrity block use the following genericLabels with extended values at the end of the vector in the following order:
- Use the optional `IA` (Integrity-Authority) field at the end of the vector to point to a DNS record containing a public key. Recommended to have a `.TXT` entry for `_BNYSCHEME.your.domain`
- Use the optional `IG` (Integrity-Algorithm) field at the end of the vector to denote the signed hash algorithm. 
- Use the optional `IV` (Integrity-Value) field at the end of the vector to provide the authenticated hash. This value should be base64 encoded with the '/' character exchanged for an underscore '_'. The IV should hash the entire contents up until the Integrity block, including the terminating '/' character from the last fact before the integrity block.

The following vector component shows performing integrity on a BnyScheme value:
```
bny://0/E10/C0/P0/F0/IA:+lepus.site/IG:+ed25519/IV:+w27RcSSnwez556zEbX8_RpNEBuh415KIeulWY7h8fs1waHMZUB2ukyigsQNqbO7jnEkveOvRcLceGK+fsz0TCQ==/

Vector (signed digest value): bny://0/E10/C0/P0/F0/
Integrity Authority: lepus.site (specifically the public key in the .TXT record _BNYSCHEME.lepus.site)
Integrity Algorithm: ed25519
Integrity Value (Signed digest of "bny://0/E10/C0/P0/F0/"): w27RcSSnwez556zEbX8_RpNEBuh415KIeulWY7h8fs1waHMZUB2ukyigsQNqbO7jnEkveOvRcLceGK+fsz0TCQ==
```

**Note** that the `+` above after the labels denotes the extended values to a parser. The integrity block should go at the end of the vector. Implementations of BnyScheme `may` omit the `+` character when generating and reading the integrity block due to the 'IA', 'IG', and 'IV' genericLabels being reserved.


An example of generating and using integirty is shown below:
1. Generate a private key using an algorithm of your choice `openssl genpkey -algorithm ED25519 -out private.pem`. Do not disclose this key.
2. Generate the public key `openssl pkey -in private.pem -pubout -out public.pem`. You will need to make this value available as a DNS TXT record. You may remove the guards for this value.
3. Generate a BnyScheme vector. Save its contents to a file such as 'bny.txt'.
4. Create a signed digested of the message `openssl pkeyutl -sign -inkey private.pem -rawin -in ./bny.txt -out signature.bin`
5. Convert the digest to base64 and replace the '/' with '_'. `cat ./signature.bin | base64  -w 0 | sed 's/\//_/g' > signature.b64`
6. The signed value is now in 'signature.b64' and can be used as your integrity value.
7. Publish the **PUBLIC KEY** at `_BNYSCHEME.your.domain`.
8. Construct the integrity block and append it to your vector.


## Scheme/Protocol Handler

## Control

The optional control field denotes the units for the vector. If omitted the control should be assumed to be "0".

Control 0x0, `0`:

| Control | Meaning | 
| -- | -- |
| 0 | Calories, grams |
| 1 | Kj, grams |
| 2-9 | Reserved |

All remaining values through to 9 are reserved for internal use to BnyScheme. Values "a" through to "f" are available for end-user specification. 

## Labels

Labels within BnyScheme should be `case insensitive`. Labels are presented here with case for legibility. The following table details the expanded forms of Labels within BnyScheme. Warning labels, which contain the reserved character 'W!' followed by a string are defined on their own. 

### Label Ordering

Vectors within BnyScheme `may` be in any order but labels `should` take the following priority for human readability with earlier entries being earlier in the vector:
- Warnings
- Vegan/Vegetarian/Other food group indicators
- Energy
- Macronutrients
- Micronutrients
- Any optional nutritional fields
- An optional Integrity block

#### Warnings 
Labels starting with 'W' are reserved for use by BnyScheme for warnings. Codes starting with 'W!C' are shorthand for 'warning contains'. Codes starting with 'W!M' shorthand for 'warning may contain'. 

### Label Tables

#### Version 0x00, `00`

The following are reserved static labels

| labelStatic | NutritionalInformation    |
| -- | -- |
| E     | calories`*`               |
| C     | carbohydrateContent       |
| P     | proteinContent            |
| F     | fatContent                |
| Fs    | saturatedFatContent       |
| Fu    | unsaturatedFatContent     |
| Ft    | transFatContent           |
| Fi    | fiberContent              |
| Sv    | servingSize               |
| Na    | sodiumContent             |
| Ch    | cholesterolContent        |
| Wtn   | Warning:TreeNuts          |
| Ve    | Vegan`~!`                 |
| Vg    | Vegetarian`~!`, not vegan |

The following are reserved generic labels.
| labelGeneric | Purpose |
| -- | -- |
| IA | Integrity Authority  |
| IG | Integrity Algorithm  |
| IV | Integrity Value      |

Legend:
- `*` will vary based off of the control code.
- `~` should not contain a numerical value following 
- `!` should be used alone, should not be used together.

AllergenLabels 0x00, `00`:
| AllergelLabel | Value |
| -- | -- |
| P     | Peanut | 
| tN    | Tree nuts |
