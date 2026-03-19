---
title: Protocol Audit Report
author: Sarthak Kumar
date: March 18, 2026
header-includes:
  - \usepackage{titling}
  - \usepackage{graphicx}
---

\begin{titlepage}
    \centering
    \begin{figure}[h]
        \centering
        \includegraphics[width=0.5\textwidth]{logo.pdf} 
    \end{figure}
    \vspace*{2cm}
    {\Huge\bfseries Protocol Audit Report\par}
    \vspace{1cm}
    {\Large Version 1.0\par}
    \vspace{2cm}
    {\Large\itshape Cyfrin.io\par}
    \vfill
    {\large \today\par}
\end{titlepage}

\maketitle

<!-- Your report starts here! -->

Prepared by: [Me with the help of patrick collins](https://github.com/sar-ubt)
Lead Auditors: 
- Solo audit by myself

# Something

# Table of Contents
- [Something](#something)
- [Table of Contents](#table-of-contents)
- [Protocol Summary](#protocol-summary)
- [Disclaimer](#disclaimer)
- [Risk Classification](#risk-classification)
- [Audit Details](#audit-details)
  - [Scope](#scope)
  - [Roles](#roles)
- [Executive Summary](#executive-summary)
  - [Issues found](#issues-found)
- [Findings](#findings)
  - [\[H-1\] Storing the password on-chain makes it visible to anyone and no longer private](#h-1-storing-the-password-on-chain-makes-it-visible-to-anyone-and-no-longer-private)
  - [Likelihood \& Impact:](#likelihood--impact)
    - [\[H-2\] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password](#h-2-passwordstoresetpassword-has-no-access-control-meaning-a-non-owner-could-change-the-password)
  - [Likelyhood \& Impact:](#likelyhood--impact)
    - [\[L-1\] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect](#l-1-the-passwordstoregetpassword-natspec-indicates-a-parameter-that-doesnt-exist-in-getpassword-function-causing-the-natspec-to-be-incorrect)
  - [Likelyhood \& Impact:](#likelyhood--impact-1)
  - [High](#high)
    - [\[H-1\] Storing the password on-chain makes it visible to anyone and no longer private](#h-1-storing-the-password-on-chain-makes-it-visible-to-anyone-and-no-longer-private-1)
    - [\[H-2\] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password](#h-2-passwordstoresetpassword-has-no-access-control-meaning-a-non-owner-could-change-the-password-1)
  - [Low](#low)
    - [\[L-1\] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect](#l-1-the-passwordstoregetpassword-natspec-indicates-a-parameter-that-doesnt-exist-in-getpassword-function-causing-the-natspec-to-be-incorrect-1)
  - [Proof-of-Concept](#proof-of-concept)
  - [\[H-1\] Storing the password on-chain makes it visible to anyone and no longer private](#h-1-storing-the-password-on-chain-makes-it-visible-to-anyone-and-no-longer-private-2)
    - [anvil-hardhat](#anvil-hardhat)
    - [\[H-2\] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password](#h-2-passwordstoresetpassword-has-no-access-control-meaning-a-non-owner-could-change-the-password-2)
    - [\[L-1\] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect](#l-1-the-passwordstoregetpassword-natspec-indicates-a-parameter-that-doesnt-exist-in-getpassword-function-causing-the-natspec-to-be-incorrect-2)

# Protocol Summary

Protocol does X, Y, Z

# Disclaimer

The Sarthak_Kumar_ team makes all effort to find as many vulnerabilities in the code in the given time period, but holds no responsibilities for the findings provided in this document. A security audit by the team is not an endorsement of the underlying business or product. The audit was time-boxed and the review of the code was solely on the security aspects of the Solidity implementation of the contracts.

# Risk Classification

|            |        | Impact |        |     |
| ---------- | ------ | ------ | ------ | --- |
|            |        | High   | Medium | Low |
|            | High   | H      | H/M    | M   |
| Likelihood | Medium | H/M    | M      | M/L |
|            | Low    | M      | M/L    | L   |

We use the [CodeHawks](https://docs.codehawks.com/hawks-auditors/how-to-evaluate-a-finding-severity) severity matrix to determine severity. See the documentation for more details.

# Audit Details 
## Scope 

```
./src/
└── PasswordStore.sol
```

## Roles



# Executive Summary
## Issues found

| Severity      | Number of issues found |
| ------------- | ---------------------- |
| High          | 2                      |
| Medium        | 0                      |
| Low           | 1                      |
| informational | 0                      |
| Total         | 3                      |

# Findings

## [H-1] Storing the password on-chain makes it visible to anyone and no longer private

## Likelihood & Impact:
- Impact : HIGH
- Likelihood : HIGH
- Severity : HIGH

### [H-2] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password

## Likelyhood & Impact:
- Impact : HIGH
- Likelihood : HIGH
- Severity : HIGH

### [L-1] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect

## Likelyhood & Impact:
- Likelihood : Wrong Information about `getPassword()` function in natspec but their is NO risk to steal funds and transfer
Ownership by attacker
- Impact : LOW(NONE)
- Severity : LOW

## High

### [H-1] Storing the password on-chain makes it visible to anyone and no longer private
### [H-2] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password

## Low

### [L-1] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect

## Proof-of-Concept

## [H-1] Storing the password on-chain makes it visible to anyone and no longer private

### anvil-hardhat                                                                                                                    
[Success] Hash: `0xeaa55fc1af480e24be406ff12090d75ade9446e380119e8e08f9a3b1c307a12c`                                                 
Contract Address: `0x5FbDB2315678afecb367f032d93F642f64180aa3`                                                                           
Block: 1
Paid: 0.000472137000472137 ETH (472137 gas * 1.000000001 gwei)

```
-------------------------------------------------------------+-------------------------------------|
| s_password | string  | 1    | 0      | 32    | 49516443757395204518384437876896412918898210405993719258753982441762571943956 | 0x6d7950617373776f726400000000000000000000000000000000000000000014 | src/PasswordStore.sol:PasswordStore |
╰------------+---------+------+--------+-------+-------------------------------------------------------------------------------+--------------------------------------------------------------------+-------------------------------------╯
```

cast parse-bytes32-string `0x6d7950617373776f726400000000000000000000000000000000000000000014`
myPassword

### [H-2] `PasswordStore::setPassword` has no access control, meaning a non-owner could change the password

Add the following to the `PasswordStore.t.sol` test file

```solidity
function test_anyone_can_set_password() public {
        vm.assume(address(1) != owner);
        vm.prank(address(1));
        string memory expectedPassword = "myNewPassword";
        passwordStore.setPassword(expectedPassword);

        vm.prank(owner);
        string memory actualPassword = passwordStore.getPassword();
        assertEq(actualPassword, expectedPassword);
    }
```

### [L-1] The `PasswordStore::getPassword` natspec indicates a parameter that doesn't exist in `getPassword()` function, causing the natspec to be incorrect

**Description:**

```solidity
/*
     * @notice This allows only the owner to retrieve the password.
     * @param newPassword The new password to set.
     */
    function getPassword() external view returns (string memory)
```
The `PasswordStore::getPassword` function signature is `getPassword()` while the natspec says it should be `getPassword(string)`.


**Impact:** the natspec is incorrect.

**Recommended Mitigation** Remove the incorrect natspec line.

```Diff
-      * @param newPassword The new password to set.
```