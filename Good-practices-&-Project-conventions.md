# Types

- Name types and interfaces without Hungarian notation

  - Bad
    ```ts
    interface IUser, interface IFormInput
    ```

  - Good
    ```ts
    interface User, interface FormInput
    ```

# Components

- Use `function` syntax instead of arrow functions `() => {}`

  - Bad
    ```ts
    const Pokemon = () => {
    ```

  - Good
    ```ts
    function Pokemon() {
    ```

- Export components right at the declaration line

  - Bad
    ```ts
    function Pokemon() {
      //code
    }

    export default Pokemon;
    ```
   
  - Good
    ```ts
    export default function Pokemon() {
    ```

# Functions

- Use `function` syntax instead of arrow functions `() => {}`

  - Bad
    ```ts
    const getPokemonList = () => {
    ```

  - Good
    ```ts
    function getPokemonList() {
    ```
# Import

- Use configured absolute path import `@/` instead of relative paths `./`, `../../` etc

  - Bad
    ```ts
    import { getPokemon } from "./lib/util"
    ```

  - Good
    ```ts
    import { getPokemon } from "@/lib/util"
    ```


# Export

  - Export things right at the declaration line

    - Bad
      ```ts
      const POKEMON_COUNT = 1224;
      function getPokemonList() {
        //code
      }

      export { POKEMON_COUNT, getPokemonList };
      ```
   
    - Good
      ```ts
      export const POKEMON_COUNT = 1224;
      export function getPokemonList() {
      ```