# The Rajya Sabha, session by session

An archive of the Rajya Sabha of India's Parliament since 1952: questions and answers, debates (as a list), bills,
attendance, assurances, Special Mentions, committees' reports and meetings (as a list), and a page for every member. It is plain HTML with small JSON files beside it.

- Read it: https://lokshastraindia.github.io/parliament-archive-rs/
- The other House: https://lokshastraindia.github.io/parliament-archive-ls/

## Where it comes from

Everything here was published by Parliament on its own website, [sansad.in](https://sansad.in), and by the Rajya Sabha's catalogue of debates.
The words of questions and answers are reproduced word for word: only the layout was tidied. Where something
is missing at the source, or could not be read, the page says so. Each record links to its official document where
there is one, and that document is what counts.

This is not an official publication, and Parliament has no part in it.

## Credit and copyright

Source: Rajya Sabha Secretariat, Parliament of India (sansad.in). The Rajya Sabha Secretariat allows its
debates to be reproduced word for word with credit.
Ministers and their offices: Lok Sabha Secretariat, Council of Ministers 1947-2015; Trivedi Centre for Political Data, Ashoka University (1990-2021); Wikipedia (CC BY-SA 4.0); Cabinet Secretariat.
Members' portraits (`people/photos/`) are small copies of those on sansad.in, Parliament of India.

If you reuse the text, give the same credit: the source, the session and the date.

## Reporting a mistake

Please open an issue: https://github.com/lokshastraindia/parliament-archive-rs/issues. Say which page it is (its address) and what is wrong.
A Secretariat, or a member, who wants something corrected or taken down can use the same address.

## For programs

`index.json` lists every session, `ministers.json` every Council of Ministers. Each record is one `<article>` with its
facts in `data-` attributes. Files ending in `.gz` are packed with gzip. `search/` lets a program find records by the
words of their subject, members and ministry without a server.
