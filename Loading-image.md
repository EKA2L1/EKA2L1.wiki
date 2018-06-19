* How does we do it ?
    - Parse the image first. This maybe EKA1 or EKA2 image.
    - Create 2 chunks: code chunk and data chunk. Throw code binary and data binary in these chunks
    - Do relocation. 

* Reference:
    - https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_lwins.cpp
    - https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_ldr.cpp
    -https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_lepoc.cpp

* Code relocation preview
https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_lepoc.cpp#L2495