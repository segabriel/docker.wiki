    RUN sed -i 's/\!includedir \/etc\/mysql\/conf.d\//includedir \/etc\/mysql\/conf.d\//' /etc/mysql/my.cnf

    sed -i "s#REDIS_DATA_STORAGE#${REDIS_DATA_STORAGE}#g" ${REDIS_CONFIG}