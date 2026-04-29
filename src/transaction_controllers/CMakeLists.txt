SET( target_name "transaction_controllers")

ADD_STATIC_LIB( TARGET_NAME ${target_name} LINK_WITH appbase )

# Public sql_serializer headers include these, so their consumers need them on the include path.
TARGET_INCLUDE_DIRECTORIES( ${target_name} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include" )
TARGET_INCLUDE_DIRECTORIES( ${test_lib} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include" )

# The public header includes <pqxx/pqxx>, and Homebrew keeps libpqxx's headers outside the compiler's
# default search paths, so locate them and put them on the include path of both library variants.
FIND_PATH( PQXX_INCLUDE_DIR pqxx/pqxx REQUIRED )
TARGET_INCLUDE_DIRECTORIES( ${target_name} PUBLIC "${PQXX_INCLUDE_DIR}" )
TARGET_INCLUDE_DIRECTORIES( ${test_lib} PUBLIC "${PQXX_INCLUDE_DIR}" )
