# Домашнее задание к занятию «Инструменты Git»

**Выполнил:** Гридин Владимир

---

# Ответы на задание 

## 1. Коммит, начинающийся на `aefea`

- **Полный хеш:** `aefead2207ef7e2aa5dc81a34aedf0cad4c32545`
- **Комментарий:** `Update CHANGELOG.md`

**Команда:** `git show aefea --quiet`

---

## 2. Ответы на вопросы

### 2.1 Тег для коммита `85024d3`

**Ответ:** `v0.12.23`

**Команда:** `git describe --tags 85024d3`

### 2.2 Родители коммита `b8d720`

**Ответ:** 2 родителя (merge-коммит):
- `56cd7859e05c36c06b56d013b55a252d0bb7e158`
- `9ea88f22fc6269854151c57167c5f0d4365c43f0`

**Команда:** `git cat-file -p b8d720`

### 2.3 Коммиты между v0.12.23 и v0.12.24

| Хеш | Комментарий |
|-----|-------------|
| 33ff1c03bb | v0.12.24 |
| b14b74c493 | [Website] vmc provider links |
| 3f235065b9 | 0.12.24 changelog |
| 7ae7bfa343 | Update CHANGELOG.md |
| d5f9411f51 | command: Fix bug when using terraform login on Windows |
| 4b6d06cc5d | Update CHANGELOG.md |
| dd01a35078 | Update CHANGELOG.md |
| 225466bc3e | Cleanup after v0.12.23 release |

**Команда:** `git log --oneline v0.12.23..v0.12.24`

### 2.4 Создание функции `providerSource`

**Ответ:** 
- **Хеш:** `5af1e6234ab6da412fb8637393c5a17a1b296204`
- **Комментарий:** `main: Honor explicit provider_installation CLI config when present`

**Команда:** `git log -S "func providerSource" --pretty=format:"%H %s"`

### 2.5 Изменения функции `globalPluginDirs`

**Ответ:** 2 коммита:
1. `8364383c359a6b738a436d1b7745d1b6fd881355` - `Push plugin discovery down into command package`
2. `c4f44b4d24c5e1eb2fd79c75f5f3c23e8b5b97f2` - `Remove config.go and update things using its aliases`

**Команда:** `git log -S "globalPluginDirs" --pretty=format:"%H %s"`

### 2.6 Автор функции `synchronizedWriters`

**Ответ:** **Martin Atkins** (mart@degeneration.co.uk)

**Команда:** `git log -S "synchronizedWriters" --pretty=format:"%H %an %ae %s" --reverse`
