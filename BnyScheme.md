
# Purpose

BnyScheme is a machine-readable shorthand notation for nutritional information. The intended purpose is to be displayed alongside a nutritional label to allow a manufacturer to provide consumers the ability to use their phones or other applications to quickly parse nutritional labels. While BnyScheme is originally pitched for Australia, it is largely universal. It is intended to be provided as a QR code on product packaging alongside a nutritional label.

## Displaying BnyScheme

A BnyScheme vector `should` be displayed as a monochrome 2D QRCode with a single border of the same colour. The bordering box for a BnyScheme vector `must` have the text 'BNY' within the frame in the top and center as shown in the example section below.

## Example

The following QRCode is a correct implementation of BnyScheme to render the nutritional information of a Musashi Protein Crisp Bar Choc Peanut (60g) as provided by the nutritional information at the following url: https://www.woolworths.com.au/shop/productdetails/153164/musashi-crisp-protein-bar-chocolate-peanut


#### QRCode
![BnySchemeExample for a Musashi Crisp Protein Bar](./img/qr-musashi-crisp.png)

#### Vector
```
bny://01/!Ml/!P/!S/!So/~T/~Se/~G/E990/P20/F9.7/Fs3.4/C9.5/Sg3.6/Fi5.6/Na0.251/Sv60/
```

#### Components
| Part | Meaning |
| -- | -- |
| `01` | Version 0, control 1 (kJ, grams, vector is per-serve) |
| `!Ml/!P/!S/!So` | Contains milk, peanut, sulphites, soy |
| `~T/~Se/~G` | May contain tree nuts, sesame, gluten |
| `E990` | 990 kJ |
| `P20/F9.7/Fs3.4` | Protein 20 g, fat 9.7 g, saturated fat 3.4 g |
| `C9.5/Sg3.6/Fi5.6` | Carbohydrate 9.5 g, sugars 3.6 g, fibre 5.6 g |
| `Na0.251` | Sodium 251 mg, written in grams |
| `Sv60` | Serving size 60 g |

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
`. Where the '//' is problematic a '+' character is also canonically correct. Note that the '+' is a literal ASCII `0x2B` and not a URL-encoded space; the character should be a literal '+' after decoding, that is, `bny 0a/P12` should be considered an invalid vector. 

```
vector         := ("bny://" / "bny+") metadata "/" factList [integrityBlock]
metadata       := version [control]            
version        := HEXDIG
control        := HEXDIG
factList       := 1*( fact "/" )
fact           := warning / measure / flag / generic
warning        := ("!" / "~") allergenCode
measure        := measureLabel number
flag           := "Ve" / "Vg"
generic        := name ":" ( number / "+" extended )
number         := 1*DIGIT [ "." 1*DIGIT ]
extended       := *( unreserved / pct-encoded )
ivValue        := 1*( ALPHA / DIGIT / "+" / "_" / "=" )
name           := see tables
allergenCode   := see tables
measureLabel   := see tables
integrityBlock := "IA:" ["+"] extended "/" "IG:" ["+"] extended "/" "IV:+" ivValue ["/"]
DIGIT          := see RFC 5234 (B.1, Core Rules)
ALPHA          := see RFC 5234 (B.1, Core Rules)
HEXDIG         := see RFC 5234 (B.1, Core Rules)
pct-encoded    := see RFC 3986 (2.1)
unreserved     := see RFC 3986 (2.3)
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

**NOTE** In the fully correct version of BnyScheme the trailing '/' is included with the single exception of at the end of an integrityBlock where it is optional. 

## Integrity 
BnyScheme provides the integrity block as an optional component to the vector. This is the recommended way to perform integrity within BnyScheme. To construct an integrity block use the following genericLabels with extended values at the end of the vector in the following order:
- Use the optional `IA` (Integrity-Authority) field at the end of the vector to point to a DNS record containing a public key. Recommended to have a `.TXT` entry for `_BNYSCHEME.your.domain`
- Use the optional `IG` (Integrity-Algorithm) field at the end of the vector to denote the signature algorithm. 
- Use the optional `IV` (Integrity-Value) field at the end of the vector to provide the signature. This value should be base64 encoded with the '/' character exchanged for an underscore '_'. The IV should sign the entire contents up until the Integrity block, including the terminating '/' character from the last fact before the integrity block.

The following vector component shows performing integrity on a BnyScheme value:
```
bny://0/E10/C0/P0/F0/IA:+lepus.site/IG:+ed25519/IV:+b6ZHZkGQ7o9KDgodHSqybtqFOVgaJ2cQSTX7pxIW8W70ukaVQ4VYCcLMym9leyMYckn_cggqu9wdvnSppuL2AA==/

Vector (Raw value): bny://0/E10/C0/P0/F0/
Integrity Authority: lepus.site (specifically the public key in the .TXT record _BNYSCHEME.lepus.site)
Integrity Algorithm: ed25519
Integrity Value (Signature of "bny://0/E10/C0/P0/F0/"): b6ZHZkGQ7o9KDgodHSqybtqFOVgaJ2cQSTX7pxIW8W70ukaVQ4VYCcLMym9leyMYckn_cggqu9wdvnSppuL2AA==
```

**Note** that the `+` above after the labels denotes the extended values to a parser. The integrity block should go at the end of the vector.

Applications that read a BnyScheme vector `must` indicate if the vector contains a signature or not. If the signature is not valid the application `must` state that the vector cannot be verified. If the vector is valid the application `must` specify the domain it was verified against.  

An example of generating and using integrity is shown below:
1. Generate a private key using an algorithm of your choice `openssl genpkey -algorithm ED25519 -out private.pem`. Do not disclose this key.
2. Generate the public key `openssl pkey -in private.pem -pubout -out public.pem`. You will need to make this value available as a DNS TXT record. You may remove the guards for this value.
3. Generate a BnyScheme vector. Save its contents to a file such as 'bny.txt' without a trailing newline.
4. Create a signature of the message `openssl pkeyutl -sign -inkey private.pem -rawin -in ./bny.txt -out signature.bin`
5. Convert the signature to base64 and replace the '/' with '_'. `cat ./signature.bin | base64  -w 0 | sed 's/\//_/g' > signature.b64`
6. The signed value is now in 'signature.b64' and can be used as your integrity value.
7. Publish the **PUBLIC KEY** at `_BNYSCHEME.your.domain`.
8. Construct the integrity block and append it to your vector.


## Scheme/Protocol Handler

A BnyScheme vector `may` be carried in its `bny://` form or in an equivalent HTTPS form `https://<host>/<vector>`, where `<vector>` is the vector with the `bny://` prefix removed. Integrity values are computed as if the vector was constructed in the `bny://` form even if the HTTPS form is used. Verifiers `must` reconstruct the `bny://` form before verifying. Vectors `must not` be placed in a query string.

## Control

The optional control field denotes the units for the vector. If omitted the control should be assumed to be "0".

Control 0x0, `0`:

| Control | Meaning | 
| -- | -- |
| 0 | Calories, grams, values per serve (g, mL) |
| 1 | kJ, grams, values per serve (g, mL) |
| 2 | Calories, grams, values per 100g or 100mL |
| 3 | kJ, grams, values per 100g or 100mL |
| 4-9 | Reserved |

All remaining values through to 9 are reserved for internal use to BnyScheme. Values "a" through to "f" are available for end-user specification. 

## Labels

Labels within BnyScheme should be `case insensitive`. Labels are presented here with case for legibility. The following table details the expanded forms of Labels within BnyScheme. Warning labels, which contain the reserved character `!`, or `~` followed by a string are defined on their own. 

### Label Ordering

Vectors within BnyScheme `may` be in any order but labels `should` take the following priority for human readability with earlier entries being earlier in the vector:
- Warnings
- Vegan/Vegetarian/Other food group indicators
- Energy
- Macronutrients
- Micronutrients
- Any optional nutritional fields
- Optional Product Name
- Optional Barcode
- An optional Integrity block

#### Warnings 
Labels starting with '!' and '~'  are reserved for use by BnyScheme for warnings. Codes starting with `!` are shorthand for 'warning contains'. Codes starting with `~` shorthand for 'warning may contain'. 

### Label Tables

#### Version 0x00, `00`

The following are reserved static labels.

| measureLabel | NutritionalInformation    |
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
| Sg    | Sugars                    |

The following are flags. 
| flag | Meaning |
| -- | -- |
| Ve    | Vegan`**`                 |
| Vg    | Vegetarian`**`, not vegan |

The following are reserved generic labels reserved for BnyScheme.
| label  | Purpose |
| -- | -- |
| IA | Integrity Authority  |
| IG | Integrity Algorithm  |
| IV | Integrity Value      |
| Bc | Barcode (`must` be written in extended form (Bc:+…), digits only, with leading zeros preserved) |
| N  | Product name         | 

Legend:
- `*` will vary based off of the control code.
- `**` should be used alone, should not be used together, should not be followed by a number

AllergenCode 0x00, `00`:
| AllergenCode | Value |
| -- | -- |
| P     | Peanut | 
| T    | Tree nuts (unspecified) |
| Ml    | Milk (dairy) |
| E    | Eggs |
| Se    | Sesame Seed |
| F    | Fish |
| C    | Crustaceans |
| Mo | Molluscs |
| So | Soy |
| G | Gluten (unspecified) |
| L | Lupin |
| S  | Sulphites/Sulfites >= 10mg/kg |
| W | Wheat |
| A | Almond |
| B | Brazil Nut |
| H | Hazelnut |
| Ca | Cashew | 
| Ma | Macadamia Nut |
| Pe | Pecan |
| Pi | Pistachio | 
| Pn | Pine nut |
| Wa | Walnut | 
| Ba | Barley containing gluten | 
| Oa | Oats containing gluten  |
| Ry | Rye containing gluten  | 
| Bp | Bee products (pollen, propolis, royal jelly)* |

Note:
- `*` Bee products (Bp) are an advisory label and not necessarily an allergen.
