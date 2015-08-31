### Specify conditional boolean fields:

    import gov.nasa.jpf.annotation.Conditional;

    ...

    @Conditional
    static FEATURE = true;
    
    void method() {
        int i = 2;
        int k = 3;
        if (FEATURE) {
            k = k + i;
        } else {
            k = k - 1;
        }
        System.out.println(k);
    }
    ============================
    Output:
        <2> : !a
        <5> : a
    ============================

You can also annotate non-static boolean fields. Thus, each object with this field creates a new feature.

Do not use **final** for conditional options, as such fields may be removed by compiler optimizations.

=====================================================================

### start VarexJ:

a) as test: see test package "cmu.*", it contains several examples for variability-aware execution

b) as JVM via command line:

java -jar ..\RunJPF.jar +native_classpath=.."path to VarexJ"\lib\* +search.class=.search.RandomSearch +featuremodel="path to the feature model"\model.dimacs +choice=TreeChoice +factory=BDD +classpath="path to the application"\bin\ A.B.Main args 