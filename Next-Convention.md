# Commit Convention
## [angular commit convention](https://www.conventionalcommits.org/en/v1.0.0-beta.4/)
angular commit convention을 따릅니다.
[commitlint](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)
```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```
### type
|type|description|
|---|---|
|***fix***|작성된 코드베이스 에서의 버그 패치 커밋을 의미합니다. (`semver`에서의 `PATCH`와 상호연관됨)|
|***feat***|코드베이스에 새로운 기능 추가 커밋을 의미합니다. (`semver`에서의 `MINOR`와 상호연관됨)|
|***build***||
|***chore***||
|***ci***||
|***docs***||
|***perf***||
|***refactor***||
|***revert***||
|***style***||
|***test***||
|***BREAKING CHANGE***|optional body나 footer 섹션이 `BREAKING CHANGE:`를 포함하는 커밋은 중대한 API 변화를 의미합니다. BREAKING CHANGE는 어떠한 type에도 추가될 수 있습니다.|

## Examples
### body에 description과 breaking change를 포함하는 커밋
```
feat: provided config object가 다른 configs룰 extend할 수 있도록 변경

BREAKING CHANGE: 이제부터 config 파일 내의 `extends` key는 다른 config 파일을 extend할 때 쓰입니다.
```

### Commit message with optional ! to draw attention to breaking change
```
chore!: drop Node 6 from testing matrix

BREAKING CHANGE: dropping Node 6 which hits end of life in April
```
### Commit message with no body
```
docs: correct spelling of CHANGELOG
```
### Commit message with scope
```
feat(lang): add polish language
```
### Commit message for a fix using an (optional) issue number.
```
fix: correct minor typos in code

see the issue for details on the typos fixed

closes issue #12
```
## Specification
The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

1. Commits MUST be prefixed with a type, which consists of a noun, feat, fix, etc., followed by an OPTIONAL scope, and a REQUIRED terminal colon and space.
2. The type feat MUST be used when a commit adds a new feature to your application or library.
3. The type fix MUST be used when a commit represents a bug fix for your application.
4. A scope MAY be provided after a type. A scope MUST consist of a noun describing a section of the codebase surrounded by parenthesis, e.g., fix(parser):
5. A description MUST immediately follow the space after the type/scope prefix. The description is a short summary of the code changes, e.g., fix: array parsing issue when multiple spaces were contained in string.
6. A longer commit body MAY be provided after the short description, providing additional contextual information about the code changes. The body MUST begin one blank line after the description.
7. A footer of one or more lines MAY be provided one blank line after the body. The footer MUST contain meta-information about the commit, e.g., related pull-requests, reviewers, breaking changes, with one piece of meta-information per-line.
8. Breaking changes MUST be indicated at the very beginning of the body section, or at the beginning of a line in the footer section. A breaking change MUST consist of the uppercase text BREAKING CHANGE, followed by a colon and a space.
9. A description MUST be provided after the BREAKING CHANGE: , describing what has changed about the API, e.g., BREAKING CHANGE: environment variables now take precedence over config files.
10. Types other than feat and fix MAY be used in your commit messages.
11. The units of information that make up conventional commits MUST NOT be treated as case sensitive by implementors, with the exception of BREAKING CHANGE which MUST be uppercase.
12. A ! MAY be appended prior to the : in the type/scope prefix, to further draw attention to breaking changes. BREAKING CHANGE: description MUST also be included in the body or footer, along with the ! in the prefix.
