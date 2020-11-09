This document outlines the various input converters supported by Little Test Creator.

# Kahoot! Reports

Little Test Creator supports converting reports generated after a finished Kahoot! game. The Kahoot! input converter reads the last spreadsheet (RawReportData Data) and goes through each row to get a unique question and determines the correct answer(s).

## Supported Question Types

 * Short answer (open ended)
 * Multiple choice
 * True/false

## Examples

[Example Kahoot! Report](https://github.com/little-apps/LittleTestCreator/raw/master/LittleTestCreator.InputConverter.Kahoot/Example%20Report.xlsx)


# Kitty Format

The Kitty format was adopted from an instructors way of formatting tests using Word documents. The Kitty input converter skips the specified number of page breaks and then reads text in a number ordered list as the question. Multiple choice as well as true/false questions contain a nested letter ordered list. The answer for the questions use the red text color.

## Supported Question Types

 * Multiple choice
 * True/false
 * Written response

## Examples

[Example Kitty Word Document](https://github.com/little-apps/LittleTestCreator/raw/master/LittleTestCreator.InputConverter.Kitty/Sample%20Kitty%20Test.docx)

# OSConcepts Format

This format was used for the format of the test bank for the Operating System Concepts (by Abraham Silberschatz) textbook. The OSConcepts converter reads questions from RTF files. An example of the question format is shown below and included in the example document.

 > 1.  When does Halloween occur?  
 > A)  July 1  
 > B)  May 5  
 > C)  October 31  
 > D)  December 25  
 >   
 > Ans:  C  
 > Section 1.1  
 > Difficulty: Easy  

## Supported Question Types

 * Multiple choice
 * True/false
 * Written response

## Examples

[Example RTF Document](https://github.com/little-apps/LittleTestCreator/raw/master/LittleTestCreator.InputConverter.OSConcepts/Example%20Test%20Bank.rtf)