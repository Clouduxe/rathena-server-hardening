# Contributing

Thanks for helping make this guide more accurate.

## What we accept

- Corrections, with a link to the source that proves them: a file and line
  in the [rAthena](https://github.com/rathena/rathena) or
  [Hercules](https://github.com/HerculesWS/Hercules) repository, an official
  advisory, or official documentation (nftables, Linux kernel, MariaDB).
- New security advisories for rAthena or Hercules, with the advisory link and
  fix commit.
- Clearer wording. Many readers use English as a second language, so short
  sentences and simple words are welcome.

## What we do not accept

- Settings that do not exist in current rAthena or Hercules, or values copied
  from old guides without a source.
- Product promotion or affiliate links.
- Exploit code or step-by-step attack instructions.

## How

1. Open an issue describing the problem, or send a pull request.
2. Keep the style: ASCII only, sentence case headings, placeholders clearly
   marked (`REPLACE_...` or documentation addresses such as `203.0.113.x`
   and `2001:db8::`).
3. If you change `configs/nftables/rathena.nft`, run `sudo nft -c -f` on it
   and say which nftables version you tested with.

## Security issues in rAthena or Hercules

Do not report them here. Report them privately to the project itself.
