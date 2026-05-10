Welcome to the mist wiki!

Mist is syntactic sugar for Rust, it allows to use the Rust language in a much cleaner syntax, while still allowing for all of the rust features to be implemented.

# How to use Mist
On your existing cargo project project (`cargo init` . or `cargo new <name>`), create a file named `mist.json`, think of this as `tsconfig.json`.

```json
{
    "src": "src",
    "output": "build"
}
```

and in your `Cargo.toml` add this in between `package` and `dependencies`:
```toml
[[bin]]
name = "main"
path = "build/main.rs"
```

additionally: in your `.gitignore`:
```
/build
```

Now mist will transpile your `src` into `build`, which then can be used by rust