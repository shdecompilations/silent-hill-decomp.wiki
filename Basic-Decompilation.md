
This is a basic guide for using **decomp.me** to create matching function decompilations. For functions inside map files refer to the [map tool](https://github.com/Vatuu/silent-hill-decomp/wiki/Tooling#Map_Tool) guide for information about sharing functions between maps.

## Fetch function assembly

Look for the `INCLUDE_ASM` macro of the function you're interested in:

`INCLUDE_ASM("asm/bodyprog/nonmatchings/bodyprog_80070B84", func_80071620)`

The first parameter is the folder containing the assembly file, in that folder you should find a file with the function name with a \*.s extension, copy the content of the file and follow to the next section.

## **[decomp.me](https://decomp.me/)** / **[m2c](https://github.com/matt-kempster/m2c)**

decomp.me allows decompiling functions using m2c, while providing a live diff view that compares the compiled C code against the original assembly, letting you edit C code directly in the browser and see the changes in real time.

Each scratch is also publicly viewable and forkable, making it easy to collaborate on the same function.

> [!NOTE]
> If you have a GitHub account you may want to login to it on decomp.me first, so scratches can be credited to you.

> [!WARNING]
> It is recommended to check if the function you are working on haven't been previously decompiled and matched.

- On the decomp.me page, head to **New scratch** > Click **PlayStation** option > Under Presets, select **Silent Hill**

- Ignore the `Diff Label` field for now.

- Paste the function assembly (`.s` file) into the **Target Assembly** box.

   * `.s` files are generated after running `make setup` in the decomp project.
   * `Diff Label` field should auto-fill after pasting it in.

- In the **Context** box, paste in the `ctx.c` content for the `.c` file that includes the function:

   * Run `tools/m2ctx.py src/bodyprog/bodyprog.c` (change to the .c file that has `INCLUDE_ASM` line for the function)
   * Copy the contents of the generated `ctx.c` into the box

- Click **Create Scratch**

This will try to create a scratch for you with decompiled output using `m2c`. The result tend to variate, sometimes it can make very closely matching C code, most of the time it create a decently enough result to get an idea to start working from and in case of a large function or one that uses many macros or inlinement it can require too much work.

> [!NOTE]
> In case of working in a function not from the engine overlay add the overlay name at the beginning of the scratch. This help keep track of each function (a comment like `// MAP0_S00`)

### Jump tables

If the function uses jump tables, decomp.me/m2c will ask for jtbl data before it can decompile:

- In this case, delete the scratch and start over with a new one.
- Before the function's assembly, include the jtbl_XXXX data that m2c requested (can usually be found in one of the `.rodata.s` file for the `.c`):

  ```asm
  .set noat      /* allow manual use of $at */
  .set noreorder /* don't insert nops after branches */

  .section .rodata, "a"
  ; jump table data here (`dlabel jtbl_XXXX` line through `.size jtbl_XXXX`)

  .section .text, "a"
  ; original function code here (`glabel func_XXXX` through `.size func_XXXX`)
  ```

The file the `INCLUDE_ASM` points to always include this, however, the assembly counterpart of the C files (used for Objdiff comparison) doesn't come with them.

### .rodata / code offset mismatch

If the function makes use of .rodata, you may notice the .rodata offsets can be wildly different compared to the original ASM. If they appear in blue, this happens because the context includes code for other functions that have their own .rodata, causing that to be added before the .rodata of the function you're working on.

This is an easy fix: simply edit the context and remove all function code after the function and struct declarations. Note that static inlines can usually be left in the context, unless those are causing decompilation issues.

Code offsets can also be affected by the same thing, causing branch targets to appear in blue despite pointing to the same code. The same fix can resolve them.
