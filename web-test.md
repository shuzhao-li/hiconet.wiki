# Using the web function

    >>> from hiconet import *
    /Library/Frameworks/Python.framework/Versions/3.7/lib/python3.7/site-packages/fuzzywuzzy/fuzz.py:11: UserWarning: Using slow pure-python SequenceMatcher. Install python-Levenshtein to remove this warning
      warnings.warn('Using slow pure-python SequenceMatcher. Install python-Levenshtein to remove this warning')
    >>> 
    >>> datadir = 'hiconet/datasets/Colombia/'
    >>> 
    >>> # show local dict first
    ... 
    >>> proj_dict = get_project_dict(_source='local', _dir=datadir)
    >>> proj_dict
    {'project': 'vivax_gardinassi', 'data_from': 'SL', 'source_id': 'Colombia', 'retrieved_data': datetime.date(2018, 1, 1), 'societies': [{'name': 'genes', 'datatype': 'transcriptomics', 'file_data_matrix': 'formatted_BTMs_diag_basel.txt', 'file_feature_annotation': '', 'file_observation_annotation': '', 'file_unstructured': ''}, {'name': 'metabolomics_HILICpos', 'datatype': 'metabolomics', 'file_data_matrix': 'HILIC_pos_diag_basel.txt', 'file_feature_annotation': 'HILIC_pos_diag_basel_feature_annotation.txt', 'file_observation_annotation': '', 'file_unstructured': ''}], 'workdir': 'hiconet/datasets/Colombia/'}
    >>> 
    >>> # web dict is different, as data are input as string (not local file)
    ... 
    >>> proj_dict = get_project_dict(_source='webtest', _dir=datadir)
    >>> 
    >>> len(proj_dict), len(proj_dict['societies']), len(proj_dict['societies'][0])
    (6, 2, 6)
    >>> 
    >>> # this is data str
    ... len(proj_dict['societies'][0]['file_data_matrix'])
    30810
    >>> 
    >>> H = webHiCoNet(proj_dict)
    number of features:  281
    number of communities:  9
    Using lcms_hcl for LC-MS metabolomics.
    (4236, 12) (8969730,)
    min_retention_time, max_retention_time 21.02259976 284.43408039999997
    Vector delta_RT len:  8969730
    number of features:  4236
    number of communities:  54
    >>> 


    >>> H.run_hiconet()
    Inferring association instruction genes metabolomics_HILICpos
    [{'observation_list_society1': ['N1', 'N2', 'N3', 'N4', 'N5', 'N6', 'SI1', 'SI2', 'SI3', 'SI4', 'SI5', 'SI6'], 'subjects': ['col1', 'col2', 'col3', 'col4', 'col5', 'col6', 'col7', 'col8', 'col9', 'col10', 'col11', 'col12'], 'observation_list_society2': ['N1', 'N2', 'N3', 'N4', 'N5', 'N6', 'SI1', 'SI2', 'SI3', 'SI4', 'SI5', 'SI6'], 'society1': 'genes', 'society2': 'metabolomics_HILICpos', 'name': 'genes_metabolomics_HILICpos', 'timepoint1': 0, 'timepoint2': 0}]

    ############################

    >>> H.combined_network[:10]
    [['genes_metabolomics_HILICpos_0_0', '8', 43, 0.9064583684554254, 2.2058949197263806e-10], ['genes_metabolomics_HILICpos_0_0', '8', 44, 0.9007508913519477, 4.1656692487029414e-10], ['genes_metabolomics_HILICpos_0_0', '8', 53, 0.8971667298168817, 6.161650612802841e-10], ['genes_metabolomics_HILICpos_0_0', '8', 30, 0.8950852532004165, 7.713435301874579e-10], ['genes_metabolomics_HILICpos_0_0', '8', 16, 0.8928549250579036, 9.790767478996382e-10], ['genes_metabolomics_HILICpos_0_0', '8', 37, 0.8925602874162193, 1.0102407782430692e-09], ['genes_metabolomics_HILICpos_0_0', '8', 8, 0.8912761581015944, 1.1575327633654517e-09], ['genes_metabolomics_HILICpos_0_0', '8', 32, 0.8902139213798084, 1.2947384597928866e-09], ['genes_metabolomics_HILICpos_0_0', '8', 4, 0.882683399278443, 2.8231714959780815e-09], ['genes_metabolomics_HILICpos_0_0', '8', 18, 0.8819013953401478, 3.056775837022087e-09]]


    >>> make_html_page("summary.html", make_js_from_network(H.combined_network[:20]))





