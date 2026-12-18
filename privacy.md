---
title: Privacy Policy
---

# Privacy Policy

**Silicon Wilson** · Apps: **Print Gate** and **Mesh Intake** (Atlassian Forge apps)

Last updated: 18 December 2026 · Contact: wilsyhope@gmail.com

## In short

- Both apps run **on Atlassian's Forge platform** ("Runs on Atlassian"). They have no server of ours behind them and they **send nothing outside your Atlassian site**: neither app declares any external service or network access.
- **Print Gate** keeps **no personal data**: no account id, no name, no email address.
- **Mesh Intake** keeps **Atlassian account ids only** (who saved a check, signed a waiver or chose an asset class). Names are read from Jira when they are shown, never stored.
- We do not sell data, we do not run analytics or advertising, and we do not use your files or data to train any AI model.

## Who we are

Silicon Wilson is a small software business based in Italy. We make the apps named above. You can reach us at **wilsyhope@gmail.com**.

## What the apps process

The apps work only inside the Atlassian site where an administrator installed them, and only with what the people using them can already see there.

| | Print Gate | Mesh Intake |
|---|---|---|
| What it reads | Work items and their attachments (3D models: STL, 3MF, OBJ); the permissions of the person using the app; on the service desk portal, what that customer is allowed to see | Work items and their attachments (game assets: GLB, glTF, FBX); the permissions of the person using the app; on the service desk portal, what that person is allowed to see; display names of the people shown on a check or a waiver |
| What it stores (in your site's Forge storage) | Workshop settings (printers, materials, rates); the unit and orientation chosen for a file; saved quotes, and whether a quote is shared with the customer; cached measurements | Budget settings; the class chosen for an asset; saved checks and waivers, and whether a check is shared with the vendor; cached measurements; an index of the account ids it holds |
| What it writes in Jira | A short summary on the work item (verdict, price and currency, material, number of copies, date) so that it can be searched; a comment, only after a person has approved its exact text; a sample request, when an administrator asks for one | A short summary on the work item (verdict, waived or not, class changed or not, date) so that it can be searched; a comment, only after a person has approved its exact text; a sample delivery, when an administrator asks for one |
| Personal data stored | None | Atlassian account ids (see below) |
| Sent outside your site | Nothing | Nothing |

File contents are read only to measure them (size, volume, polygon count, texture memory and similar). The measurements are kept; the files are not copied anywhere.

## Personal data in Mesh Intake

A waiver has to say who signed it, so Mesh Intake keeps the Atlassian **account id** of the person who saved a check, signed a waiver or chose a class, and nothing else about them. The person's display name is read from Jira at the moment it is shown.

As Atlassian's privacy rules for apps require, the app reports the account ids it holds to Atlassian once a week through the Forge personal data reporting API. When Atlassian answers that an account has been closed, the app removes that account id from every record that held it. A waiver signed by a closed account stays valid and shows "a former user". The short summary the app writes on the work item never contains an account id.

## AI and Rovo

The apps offer actions and tools that Atlassian **Rovo** agents (and other agents through Atlassian's Rovo MCP server) can call. The measurements and checks the apps perform are **deterministic calculations, not AI**. Whatever an agent does with the results is processed by Atlassian under your agreement with Atlassian. The apps do not call any other AI service.

## Logs

Forge gives app developers technical logs. Ours contain work item keys, attachment identifiers, file names and sizes, timings and error messages. They do not contain file contents, names of people or account ids. We use them only to find and fix faults. An administrator of your site can turn off our access to the logs, or view and download them, from admin.atlassian.com.

## Where the data lives and for how long

App data is held in Atlassian's Forge storage for your site, under Atlassian's infrastructure and data residency rules. We do not operate any other storage and we do not read your data. It stays in your site's storage while the app is installed. When the app is uninstalled, what Atlassian deletes, and when, follows Atlassian's Forge data retention rules.

## Your rights

Because the data sits in your site, requests about it (access, correction, erasure) are best made to your site administrator or to Atlassian, who can act on it directly. If you write to us, we will help as far as we can. If you email us for support, we process your email address and your message only to answer you, and keep them only as long as needed for that.

If you are in the EU or UK you also have the right to complain to your data protection authority. In Italy that is the *Garante per la protezione dei dati personali*.

## Children

The apps are business tools and are not meant for children.

## Changes

If we change this policy we will update the date above. If a change affects what the apps do with data, we will say so in the app listing.

## Contact

Silicon Wilson · wilsyhope@gmail.com
