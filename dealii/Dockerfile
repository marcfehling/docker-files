ARG IMG=resolute # Ubuntu image that contains all corresponding dependencies.

FROM dealii/dependencies:$IMG

USER root

USER $USER
WORKDIR $HOME

# Check both installed variants as the default runtime user.
RUN python3 -c "import sysconfig; sysconfig.get_path('purelib')" && \
    python3 -m site && \
    python3 -c "import PyDealII.Debug" && \
    python3 -c "import PyDealII.Release"
