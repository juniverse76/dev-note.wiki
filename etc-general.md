* bash_profile
  <pre>
  export CLICOLOR=1
  export LSCOLORS=ExGxBxDxCxEgEdxbxgxcxd
  alias l="ls -l"
  alias ll="ls -al"
  </pre>

* sublime text 3
  - package control
    <pre>
    import urllib.request,os,hashlib; h = '6f4c264a24d933ce70df5dedcf1dcaee' + 'ebe013ee18cced0ef93d5f746d80ef60'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
    </pre>
  - vi mode
    <pre>
    "ignored_packages":	[""],
    "vintage_start_in_command_mode": true
    </pre>
    - `defaults write com.sublimetext.3 ApplePressAndHoldEnabled -bool false`