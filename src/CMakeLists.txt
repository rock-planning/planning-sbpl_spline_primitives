rock_library(sbpl_spline_primitives
    SOURCES 
            SbplSplineMotionPrimitives.cpp
    HEADERS 
            SbplSplineMotionPrimitives.hpp
            SplinePrimitivesConfig.hpp
    DEPS_PKGCONFIG 
            base-types)

# Minimum standard only, newer compiler defaults are kept
target_compile_features(sbpl_spline_primitives PUBLIC cxx_std_11)
