## Testing with local compilation

The sphinx documentation can be compiled locally to test formatting, links etc. 

### Preparation

See the requirements file (``requirements.txt``) and make sure you have installed all the dependencies for compiling the documentation, e.g.:

- ``sphinx``, install from [conda](https://anaconda.org/anaconda/sphinx)
- ``nbsphinx`` (to compile jupyter notebooks), install from [conda](https://anaconda.org/conda-forge/nbsphinx)
- ``sphinx-copybutton`` (to copy code with a single click), install from [conda](https://anaconda.org/conda-forge/sphinx-copybutton)

### Compile

1. Activate the Python environment where all these packages are installed
2. Navigate to the path ``/do-mpc/documentation/``
3. Execute the batch script ``make.bat`` from the terminal with activated environment:

```
make html
```

4. Watch the compilation.

Unfortunately, you might see some warnings during compilation that I should take care of at some point ... example:

```
/Users/.../Documents/git_repos/do-mpc/documentation/source/mhe_example.ipynb:338: WARNING: Unexpected indentation.
/Users/.../Documents/git_repos/do-mpc/documentation/source/mhe_example.ipynb:336: WARNING: Inline interpreted text or phrase reference start-string without end-string.
```

In the end you should see something like this, however:

```
copying notebooks ... [100%] mhe_example.ipynb                                                         
highlighting module code... [100%] do_mpc.simulator                                                    
writing additional pages... search done
copying images... [ 55%] ../build/doctrees/nbsphinx/example_gallery_oscillating_masses_discrete_37_0.pncopying images... [100%] static/orthogonal_collocation.svg                                             
copying static files... done
copying extra files... done
dumping search index in English (code: en)... done
dumping object inventory... done
build succeeded, 14 warnings.

The HTML pages are in build/html.
```

### View the resulting pages

Navigate to ``build/html`` and open any of the created files, e.g. ``do_mpc.html`.