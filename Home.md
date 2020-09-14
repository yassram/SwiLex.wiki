<p align="center">
    <img src="https://github.com/yassram/SwiLex/blob/main/SwiLex.png" width="45%" alt=“SwiLex”/>
    <br>
    <img src="https://img.shields.io/badge/Swift-5.2-orange.svg"/>
    <img src="https://img.shields.io/badge/swiftpm-compatible-brightgreen.svg"/>
    <img src="https://img.shields.io/badge/platforms-iOS%20|%20macOS%20|%20Linux-brightgreen.svg"/>
    <a href="https://github.com/yassram/SwiLex/actions">
        <img src="https://github.com/yassram/SwiLex/workflows/TestSuite/badge.svg"/>
    </a>
    <a href="https://twitter.com/ramsserio">
        <img src="https://img.shields.io/badge/twitter-@ramsserio-blue.svg"/>
    </a>
    <br>
<strong>A universal lexer library in Swift.</strong>
</p>

## Introduction
In computer science a Lexer or a tokenizer is a program that converts a sequence of charachters (raw string) into a sequence of tokens. 

SwiLex is a universal lexer which means that you can use it to build *any* lexer only by defining your tokens in a swift enum (in few lines of code). 

*And soon with **SwiParse** it will allow to build a full Parser.*


## Features
- [x] Tokens defined using only a simple `SwiLexable` enum.
- [x] Support conditional tokens with custom modes.
- [x] Support actions on each match by implementing the `onLex(raw: Substring)` function.
- [x] Errors with line number and the issue's substring.
- [ ] Add detailed documentation with more examples.
- [ ] Support Cocoapods and Carthage.
- [ ] 🔥 Create **SwiParse**, a tool that can be linked to **SwiLex** to generate a full parser. *(in progress ...)* 🔥
