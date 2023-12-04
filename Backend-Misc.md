Cookie name: `JSESSIONID`

`shell.nix` for the backend
```nix
{ pkgs ? import <nixpkgs> { } }: pkgs.mkShell {
  packages = with pkgs; [
    gradle
    jdk
  ];
}
```