
## 2026/12/16 - Version 0.4.1
- Bug fix in init methods caused by the output method being renamed in the new architecture.
- 
## 2026/12/06 - Version 0.4.0
- Renaming the method from 'confidence test' to 'convert_text_to_braille_data'.
- convert_text_to_braille_data(): Modification of redundant processing, utilizing Braille data already calculated by core_processing_engine(), without altering the final output.
- ReadMe update.

## 2026/11/19 - Version 0.3.3
- Renamed the Translate Group argument from type to output_format for improved API clarity.
- Added output format constants and standardized output format selection across Translate Group methods.
- Added dedicated documentation for Translate Group (0002), including collections, tokenization, conversion rules, and output formats.

## 2026/11/18 - Version 0.3.2
- Renamed the Registry Group argument from type to collection for improved API clarity.
- Added Registry Group constants documentation and usage examples. 
- Added a quick-reference section documenting Registry Group (0001) method signatures and return types. 
- Added dedicated documentation for append_braille_letter_IO(). 
- Added JSON, XML, and CSV import examples for append_braille_letter_IO(). 
- Added references to the **BrailleBaseIO** documentation for external data file creation.

## 2026/11/17 - Version 0.3.1
- Renamed CJK methods and constants to Syllabic.
- Renamed Symbol methods and constants for naming consistency.
- Improved documentation for configure_token(), get_token_size(), and tokenize_text().

## 2026/11/14 - Version 0.3.0
- Renamed translate_text_to_braille() to convert_text_to_braille_data().
- Consolidated Braille conversion outputs into a single method supporting ten return types (0–9).
- Centralized index generation to avoid repeated conversions.
- Standardized data retrieval for all output types, including full data and mirrored Braille.
- Preserved the default behavior: unrecognized types return the standard Braille character list (type 0).
- Reduced the number of methods dependent on the conversion method from 18 to 13.

## 2026/9/6 - Version 0.2.9 Sumary
- Update to the logic that processes uppercase and lowercase characters.
