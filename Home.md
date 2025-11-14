# Purpose
*SymP* (**Sym**link **P**opulate) is a CLI program written in [`fish`](https://fishshell.com/ "Official fish shell website") that *SymP*ly *Sy*ncs (overwrites) directories by *SymP*linking the whole directories (unlike `cp -r --symbolic-link` that only symlinks the files), while conserving the unique parts of the target (unlike `ln -s`)

This means that if there are 2 directories that have the same name and child files (i.e., the directory is a *pure* subset), they will be *SymP*linked as a whole  
Meaning that any changes to that directory (in either the source or target) after-wards would also appear in the other places  
This is just like doing `ln -s`, but recursively based on the rules above  
In other words, it *SymP*links files with the fewest symlinks as possible
