# Getting the code

See [Checking out source](Checking out source).

# Submitting code

The source code of LLV8 mostly follows the [Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml) so you should familiarize yourself with those guidelines. You can find the presubmit checks helpful:

> `tools/presubmit.py`

The presubmit script uses a linter from Google, `cpplint.py`. It can be obtained from [here](http://google-styleguide.googlecode.com/svn/trunk/cpplint/cpplint.py).

## Look out for breakage or regressions

Before submitting your code please run the regression tests.