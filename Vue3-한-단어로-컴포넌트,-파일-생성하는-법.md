### eslintrc.cjs
ESLint 설정파일을 사용한다면 eslintrc.cjs에 rules를 추가한다.
```cjs
module.exports = {
  /* *** */
  rules: {
    'vue/multi-word-component-names': 0
  }
}

```

### package.json
따로 설정파일을 사용하지 않는다면 package.json에 rules를 추가한다.
```cjs
{
  /* *** */
  rules: {
    'vue/multi-word-component-names': 0
  }
}

```