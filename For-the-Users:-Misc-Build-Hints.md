### Dealing with Dependencies:

You can force CMake to ignore an optional dependencies passing the option -DCMAKE_DISABLE_FIND_PACKAGE_{PACKAGE}=True.

For instance:

    # tell cmake to ignore ICU
    % cmake -DCMAKE_DISABLE_FIND_PACKAGE_ICU=True

