Typescript를 기반으로 React에서 Eslint와 Prettier를 적용하는 방법에 대해 정리한 내용입니다.

## Install

```bash
npm i -D eslint prettier
npm i -D @typescript-eslint/eslint-plugin @typescript-eslint/parser
npm i -D eslint-config-airbnb eslint-config-prettier
npm i -D eslint-plugin-prettier eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y eslint-plugin-import
``` 

-  `eslint` : 코드의 문법을 검사하는 린팅과 코드의 스타일을 잡아주는 포맷팅 기능
-  `prettier` : 코드의 스타일을 잡아주는 포맷팅 기능
-  `@typescript-eslint/eslint-plugin` : Typescript 관련 린팅규칙을 설정하는 플러그인
-  `@typescript-eslint/parser` : Typescript 를 파싱하기 위해 사용
-  `eslint-config-airbnb` : airbnb 코딩규칙을 사용(리액트 코딩규칙 포함)
-  `eslint-config-prettier` : prettier와 충돌을 일으키는 ESLint 규칙들을 비활성화 시키는 config
-  `eslint-plugin-prettier` : Prettier에서 인식하는 코드상의 포맷 오류를 ESLint 오류로 출력
-  `eslint-plugin-react` : React에 관한 린트설정을 지원
-  `eslint-plugin-react-hooks` : React Hooks의 규칙을 강제하도록 하는 플러그인
-  `eslint-plugin-jsx-a11y` : JSX 내의 접근성 문제에 대해 즉각적인 AST 린팅 피드백을 제공
-  `eslint-plugin-import` : ES2015+의 import/export 구문을 지원하도록 함


## Prettier

```json
// .prettierrc
{
  "tabWidth": 2,
  "tabs": false,
  "semicolons": true,
  "singleQuote": true,
  "trailingComma": "all",
  "arrowParens": "always",
  "endOfLine": "auto",
  "printWidth": 80
}
```

## Eslint



```json
// .eslintrc
{
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint", "import"],
  "extends": [
    "airbnb",
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:import/errors",
    "plugin:import/warnings",
    "plugin:import/typescript",
    "plugin:import/recommended",
    "plugin:storybook/recommended",
    "plugin:prettier/recommended"
  ],
  "overrides": [],
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": ["./tsconfig.json"],
    "tsconfigRootDir": "./",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "ignorePatterns": ["dist", "vite.config.ts"],
  "rules": {
    "import/order": [
      "error",
      {
        "groups": ["builtin", "external", "parent"],
        "pathGroups": [
          {
            "pattern": "{react,react/*,react-dom,react-dom/*,react-router-dom,react-router-dom/*}",
            "group": "builtin",
            "position": "before"
          }
        ],
        "pathGroupsExcludedImportTypes": ["builtin"],
        "alphabetize": {
          "order": "asc",
          "caseInsensitive": true
        },
        "newlines-between": "always-and-inside-groups"
      }
    ],
    "import/default": "off"
  },
  "env": {
    "browser": true,
    "es2021": true
  },
  "settings": {
    "import/parsers": {
      "@typescript-eslint/parser": [".ts", ".tsx"]
    },
    "import/resolver": {
      "typescript": {
        "project": ["./tsconfig.json"],
        "sourceType": "module"
      }
    }
  }
}
```

현재 설정한 import 관련 설정입니다.

- `import/order`: 지정된 모듈의 순서를 정렬, 첫번째 인자에 error를 넘겨줌으로써 순서 문제 발생시 오류를 출력
  - `group`: 각 그룹별로 모듈 순서를 정의
  - `pathGroups`: 추가적으로 옵션을 설정하고 싶은 경로를 그룹화
    - `pattern`: 해당 패턴에 해당하는 모듈을 그룹화
    - `group`: 적용될 그룹 지정
    - `position`: 그룹의 위치를 지정 (해당 그룹에 앞, 뒤를 지정, 생략할 경우 그룹고 같이 배치)
    - `pattern`: 해당 패턴에 해당하는 모듈을 그룹화
  - `pathGroupsExcludedImportTypes`: 구성된 pathGroup에서 처리하지 않는 가져오기 유형을 정의
  - `alphabetize`: 그룹 내에서 알파벳을 기준으로 정렬 순서를 정의
    - `order`: 알파벳 순서를 지정 (asc: 오름차순, desc: 내림차순)
    - `caseInsensitive`: 대소문자 무시 여부
  - `newlines-between`: 그룹 상이에 줄바꿈 허용 여부
       
